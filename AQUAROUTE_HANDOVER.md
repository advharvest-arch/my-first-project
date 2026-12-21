# AquaRoute — технический handover

Дата аудита: 22 декабря 2026 года.  
Репозиторий: `advharvest-arch/my-first-project`.  
Язык отчёта: русский.  
Назначение: передача проекта другому ИИ-разработчику без потери архитектурного и экспериментального контекста.

## 0. Как читать этот документ

### 0.1. Источники и степень достоверности

Отчёт собран из:

1. фактического дерева текущей ветки `cursor/aquaroute-e42-routing-candidates-eb0a` на коммите `d2cb7f8`;
2. всех доступных Git refs, истории коммитов и стека экспериментальных веток;
3. стабильного снимка Water Router `80e9a27`;
4. SQL, Python и TypeScript исходников;
5. README и отчётов `sea-map/docs/**`, `water-data/docs/**`;
6. автоматических тестов и сохранённых benchmark-результатов;
7. доступной истории диалога о Селигере и Water Router.

Обозначения:

- **Факт** — прямо подтверждён исходным кодом, тестом, Git или сохранённым отчётом.
- **Исторический результат** — измерение/наблюдение из документа или диалога; в текущей среде заново не измерялось.
- **Гипотеза** — правдоподобное объяснение без окончательного доказательства.
- **Неизвестно** — данных нет; значение нельзя честно восстановить.

### 0.2. Критически важное устройство Git

Проект не существует как одна линейная «готовая» ветка:

- текущая E4.2-ветка содержит production frontend, старые/пилотные движки и актуальный PostGIS-контур;
- экспериментальный Water Router с CDT/A*/касательными находится в отдельном стеке веток;
- его стабильное дерево — `80e9a27` (`origin/cursor/water-router-open-los-eb0a`);
- `origin/cursor/water-router-shore-block-eb0a` заканчивается revert-коммитом `66c0b02`, дерево которого совпадает с `80e9a27`;
- Water Router не следует считать автоматически слитым в текущую E4.2-ветку.

В архиве передачи текущая ветка и стабильный Water Router поэтому разложены отдельно.

Отдельный документ сравнения всех веток и движков:
[`BRANCH_COMPARISON.md`](BRANCH_COMPARISON.md).
Минимальный набор геоданных Селигера:
[`handover/testdata/`](handover/testdata/).

---

# 1. Общая концепция проекта

## 1.1. Конечная цель

AquaRoute — интерактивная карта для построения водных маршрутов между точками A и B. Конечный пользователь должен:

1. открыть карту;
2. поставить начало, конец и при необходимости промежуточные точки;
3. получить правдоподобный судовой маршрут, который:
   - проходит по воде;
   - не пересекает острова, плотины и сушу;
   - учитывает реальную связность рек, каналов, озёр, водохранилищ и морей;
   - не придумывает соединения между близкими, но несвязанными водоёмами;
4. увидеть длину, ETA, направление, описание участков;
5. при необходимости экспортировать GPX или поделиться URL.

Исходная формулировка от 25 июля 2026 года: «сделай онлайн карту мира с
прокладкой маршрута по воде». Затем добавились: любое число редактируемых
точек, корректный пересчёт после drag/delete, встречные параллельные полосы и
стрелки, ETA до минуты, itinerary по именованным участкам, быстрый первый paint
и проверенная публичная ссылка после изменений. Главный UX-инвариант: если
водный путь не найден, вернуть `route_not_found`, не показывать direct chord
как успешный маршрут и не экспортировать его в GPX.

Долгосрочная цель — не только демо по Селигеру, а масштабируемая водная сеть России, а затем мира, с локальным источником данных и контролируемой топологией.

## 1.2. Изначальные и неизменные требования

Подтверждённые инварианты:

- маршрут не должен проходить по суше;
- точки на суше или острове нельзя молча «притягивать» к воде;
- водоёмы нельзя связывать только по близости, сходству имён или пересечению буферов;
- топологическое соединение должно иметь доказательство из OSM-идентичности или явно проверенного гидротехнического портала;
- нельзя дорисовывать синтетические длинные seams/chords для сокрытия пробелов данных;
- `name=*` — отображение, не ключ связности;
- разрывы исходной геометрии должны сохраняться и диагностироваться, а не незаметно сшиваться;
- шлюзы, плотины, водосбросы и водопады должны быть барьерами/порталами, а не обычными рёбрами;
- экспериментальные контуры должны быть изолированы от production WRG/BRouter до отдельного решения о включении;
- корректность и безопасность важнее того, чтобы «любой ценой» вернуть маршрут.

Для Water Router зафиксированы четыре допустимых механизма OSM-связности:

1. `SHARED_NODE`;
2. `SHARED_WAY`;
3. `RELATION_ROLE`;
4. `ENDPOINT_ON_POLYGON`.

## 1.3. Как менялась концепция

1. **Мировая морская карта.** Начало — Leaflet + `searoute-ts` для морских маршрутов.
2. **Российские внутренние воды.** Добавлен сложный legacy pipeline: маски озёр, BRouter, OSM/Overpass, safety validators, ручные fairway/via/barrier знания.
3. **WaterGraph.** Появился отдельный графовый контур с OSM centerlines, Dijkstra, provenance и shadow-диагностикой. Включение по умолчанию не произошло.
4. **Hybrid pilot.** За флагом `?wg=1`: WaterGraph → validator/hydro → fallback в legacy/BRouter.
5. **Локальная база.** `water-data` отделена от frontend и маршрутизации: PostGIS + офлайн PBF + provenance + staging/conflict workflow.
6. **Seliger Water Router.** Отдельный research-only стек: строгая OSM-топология, CDT NavMesh, A*, clearance cost, funnel, global LOS, Steiner и vertex-based string pulling.
7. **Последняя остановка.** Попытка строго обходить внешние мысы привела к хаотичным петлям и самопересечениям; её откатили к `80e9a27`.

## 1.4. Текущий результат

### Реализовано и используется в основном frontend

- Leaflet-карта и basemap failover;
- морская маршрутизация `searoute-ts`;
- inland legacy pipeline Phase A/B/C/Overpass;
- BRouter provider и его cache/dedup;
- safety/hydro validators;
- ETA, длина, itinerary, GPX, share URL;
- диагностические RouteTrace и benchmarks.

### Реализовано, но экспериментально/по флагу

- Hybrid WaterGraph (`?wg=1`);
- long-span segmentation (флаг по умолчанию выключен);
- Seliger Water Router (`?waterRouter=1`, только в отдельном Git-снимке);
- mesh overlay (`?showMesh=1`);
- локальная PostGIS-инфраструктура и routing candidate views — пока не подключены к frontend.

### Работает частично

- внутренние воды: качество сильно зависит от маски, BRouter и полноты OSM;
- Belomor полный маршрут исторически работал, но lock portals не являются полноценной моделью;
- Volga–Baltic member coverage полная, но геометрия фрагментирована;
- Seliger строит связанные маршруты, но финальное геометрическое спрямление остаётся компромиссным.

### Не реализовано

- единый production graph, построенный из `water-data`;
- автоматическая Russia-wide/World-wide генерация NavMesh;
- полноценная модель шлюзов и классов судов;
- гарантированно land-safe глобальное спрямление;
- spatial index для быстрого point-in-triangle в research Water Router;
- персистентный precomputed NavMesh/graph service;
- формальная оптимизация по судоходным ограничениям, глубинам и габаритам.

---

# 2. Полная архитектура

## 2.1. Структура репозитория

```text
/
├── README.md                         # почти пустой root README
├── sea-map/                          # основной TypeScript/Vite frontend
│   ├── src/
│   │   ├── main.ts                   # UI, A/B, запрос маршрута, отрисовка
│   │   ├── map-boot.ts               # быстрый первый paint карты
│   │   ├── basemap.ts                # OSM/Esri/CARTO/offline basemaps
│   │   ├── hybrid.ts                 # inland/sea orchestration
│   │   ├── waterways.ts              # legacy inland Phase A/B/C/Overpass
│   │   ├── brouter.ts                # внешний brouter.de + vias/split
│   │   ├── open-lake.ts              # mask/grid/A* для открытой воды
│   │   ├── water-graph*.ts           # экспериментальный WaterGraph
│   │   ├── watergraph-hybrid-router.ts
│   │   ├── validate-water-route.ts   # route safety
│   │   ├── hydro-*.ts                # барьеры и hydro gate
│   │   ├── routing-rules.ts          # ручные via/fairway/barrier знания
│   │   ├── route-trace.ts            # диагностика
│   │   ├── user-test-presets.ts      # ручные эталонные маршруты
│   │   └── __tests__/                # Vitest
│   ├── scripts/                      # benchmarks
│   ├── docs/                         # E1/E2 отчёты
│   ├── research/                     # S-57/open-RU исследования
│   ├── package.json / package-lock.json
│   └── vite.config.ts
├── water-data/                       # изолированная PostGIS-инфраструктура
│   ├── docker-compose.yml
│   ├── db/init/001..011*.sql         # schema/tables/views
│   ├── db/smoke/*.sql                # диагностика
│   ├── ingest/*.py, *.sh             # PBF import/merge/audit/download
│   ├── docs/E3_*.md, E4_*.md
│   └── data/                         # локальные PBF/выгрузки, gitignored
├── docs/                             # опубликованные static assets
└── Каркас КП17.dwg                   # отдельный CAD-файл, с роутером не связан
```

Стабильный Water Router существует в Git ref `80e9a27`:

```text
water-data/research/
├── requirements.txt
├── water_topology/
│   ├── osm_store.py                  # in-memory OSM store
│   ├── rings.py                      # relation ring reconstruction
│   ├── build_water_graph.py          # четыре типа OSM connectivity
│   ├── build_navmesh.py              # CDT + Steiner + dual graph
│   ├── build_corridors.py            # buffers линейных водотоков
│   ├── route.py                      # unified graph, A*, smoothing
│   ├── api.py                        # FastAPI POST /api/route
│   └── discover/fetch/export/...     # исследование и визуализация
└── tests/
    ├── fixtures/seliger_store.json.gz
    └── test_*.py
```

Frontend-часть этого снимка:

- `sea-map/src/seliger-debug-overlay.ts`;
- `sea-map/src/seliger-debug.ts`;
- `sea-map/vite.config.ts`;
- изменения `main.ts` для `?waterRouter=1`.

## 2.2. Языки и зависимости

### Frontend

- TypeScript `~6.0.2`;
- Vite `^8.1.1`;
- Vitest `^4.1.11`;
- Leaflet `^1.9.4`;
- `searoute-ts` `^2.2.0`;
- `topojson-client` `^3.1.0`;
- Node typings `^22.20.1`;
- `tsx` `^4.23.12`;
- lock-файл присутствует.

Фактически разрешённые версии в `package-lock.json`: Leaflet `1.9.4`,
`searoute-ts 2.2.0`, `topojson-client 3.1.0`, TypeScript `6.0.3`,
Vite `8.1.5`, Vitest `4.1.11`, `tsx 4.23.12`,
`@vitejs/plugin-legacy 8.2.3`.

Аудит выполнялся в Node `22.24.0`, npm `10.9.9`, но это версия среды, не зафиксированный engine requirement.

### PostGIS/import

- image `postgis/postgis:16-3.5`;
- Python (в среде аудита 3.12.3, в проекте точная версия не pin);
- `osmium>=4.0`;
- `psycopg2-binary>=2.9`.

### Water Router

- `shapely>=2.0`;
- `pyproj>=3.6`;
- `fastapi>=0.115`;
- `uvicorn>=0.32`.

Python-зависимости заданы нижними границами без lock-файла, поэтому воспроизводимость не полная.

## 2.3. Движки маршрутизации

| Движок | Статус | Назначение |
|---|---|---|
| `searoute-ts` | основной для моря | мировая морская сеть |
| Legacy inland `waterways.ts` | основной inland | Phase A lake mask, Phase B BRouter, Phase C candidates, Overpass fallback |
| BRouter (`brouter.de`) | внешний provider | речные/канальные линии, long spans |
| Open-lake grid A* | активная часть legacy | маршрут внутри известной маски озера |
| WaterGraph | experimental/shadow | доказуемая centerline/mask graph topology |
| Hybrid WaterGraph | pilot, `?wg=1` | WaterGraph first, legacy fallback |
| WRG demo/CDT | отдельный исторический стек веток | physical mesh/funnel prototype; не текущий production |
| Seliger Water Router | research branch `80e9a27` | строгая OSM topology + CDT + A* |
| ruler/direct | UI режим, не навигация | измерение прямой |

Почему несколько движков: ни один источник в одиночку не даёт одновременно глобальное покрытие, строгую водную геометрию, lock semantics и приемлемую latency.

## 2.4. Production flow: клик A/B → линия

```text
Leaflet click
  → main.ts: waypoints
  → computeWaterRoute()
  → measureHybridChain()
  → для inland: measureWaterChain()
      → optional Hybrid WaterGraph (?wg=1)
      → Phase A: shared lake mask / open-lake grid A*
      → optional long-span segmentation
      → Phase B: BRouter adaptive
      → Phase C: до 3×3 endpoint candidates + BRouter/open lake
      → cached OSM lines
      → Overpass fetch + local graph fallback (span ≤ 120 km)
      → validateWaterRoute + hydro gate + endpoint reach
  → routingGeometry/displayGeometry
  → Leaflet polyline, stats, itinerary
  → background polishWaterPath()
  → GPX/share/elevation
```

Ключевые места: `sea-map/src/main.ts:1275-1459`, `hybrid.ts`, `waterways.ts:3337+`, `waterways.ts:4091+`.

Фактические пороги production UI (E4.2, **Факт** по коду):

- `routePrefer()` в типичном UI возвращает `'river'` — searoute-ts для inland не выбирается;
- click/waterway snap max ~3 km; verified lake 10 km; unverified lake/BRouter 5.5 km;
- shared-lake BRouter only if geodesic ≤ 150 km;
- flags: WaterGraph default false; BRouter cache/dedup true; long-span/early-stop/parallel false;
- BRouter cache 5 min success / 30 s negative;
- hydro gate отклоняет только high-confidence illegal dam; Dubna/Rybinsk — ручные known barriers;
- `hydro-barriers.ts` POC не подключён к runtime path.

## 2.5. Water Router flow

```text
?waterRouter=1
  → overlay перехватывает два клика
  → POST /api/route {start:[lon,lat], end:[lon,lat], includeMesh}
  → singleton UnifiedWaterRouter загружает seliger_store fixture
  → проекция EPSG:4326 → EPSG:32636
  → locate start/goal in triangle or corridor
  → A* unified graph
  → reconstruct triangle sleeves/corridor centerlines
  → local LOS/funnel
  → global vertex_string_pull
  → lon/lat GeoJSON + optional visited triangles
  → Leaflet route + mesh panes
```

Vite proxy `/api` направляет запросы на `127.0.0.1:8000`; preview работает на `4173`.

## 2.6. Зависимости модулей

```text
main.ts
 ├─ hybrid.ts
 │   ├─ searoute-ts
 │   └─ waterways.ts
 │       ├─ brouter.ts → brouter.de
 │       ├─ open-lake.ts → lake-mask-cache.json / OSM masks
 │       ├─ watergraph-hybrid-router.ts → water-graph*.ts
 │       ├─ validate-water-route.ts
 │       ├─ hydro-gate.ts / hydro-index.ts
 │       └─ Overpass fetch/cache
 └─ Leaflet/basemap.ts

Water Router (отдельный ref):
api.py
 └─ route.py
     ├─ build_water_graph.py → osm_store.py
     ├─ build_navmesh.py → rings.py → Shapely/PyProj
     └─ build_corridors.py

water-data (пока без runtime связи с frontend):
PBF → import_osm.py → staging_* → merge_staging.py
 → water.objects/object_members/conflicts
 → routing_relevance VIEW → routing_candidates VIEW
```

---

# 3. Источники картографических данных

## 3.1. Отображение

| Источник | Роль |
|---|---|
| OpenStreetMap raster tiles | базовая карта, не граф |
| Esri World Street Map | fallback tiles |
| CARTO Voyager | опционально при `VITE_CARTO_API_KEY` |
| Natural Earth/TopoJSON `land-110m.json` | offline land basemap |
| Esri satellite/topographic sources | альтернативные basemaps |

Basemap не должен использоваться как routing truth.

## 3.2. Маршрутизация

| Источник | Использование |
|---|---|
| `searoute-ts`/Eurostat sea network | морские маршруты |
| BRouter public HTTP | inland geometry |
| OSM Overpass | fallback centerlines/ways и lake masks |
| bundled lake masks | Phase A open-water routing |
| OSM relation fixtures | Belomor/WaterGraph experiments |
| PBF openstreetmap.fr | локальная PostGIS |
| ручные fairway/via/barrier constants | legacy коррекция известных коридоров |
| open Russian knowledge samples | advisory metadata, не topology |

## 3.3. OSM/PBF pipeline

Загрузка выполняется скриптами:

- `download_belomor.sh`;
- `download_karelia.sh`;
- `download_leningrad.sh`;
- `download_vologda.sh`.

PBF не коммитятся. Импорт `import_osm.py` двухпроходный:

1. `IndexHandler` находит water-tagged node/way/relation и relation members;
2. `MaterializeHandler` строит геометрию только нужных ID;
3. closed water ways превращаются в polygon;
4. area relations строятся libosmium как multipolygon;
5. waterway relation строится как упорядоченный `MultiLineString` реальных member ways;
6. LineMerge и synthetic seams запрещены;
7. данные идут в staging, затем транзакционно merge в canonical.

## 3.4. Что теряется/искажается

- импорт отбирает water-tagged объекты и members; не весь PBF;
- member без geometry в extract может остаться только ссылкой;
- relation geometry может быть частичной;
- canonical geometry может остаться старой из-за `keep_canonical`, даже если новые members уже загружены;
- направление member ways не нормализуется;
- navigability, depth, seasonal limits, vessel class из одних тегов не выводятся;
- `water_type` — упрощённая классификация, source-of-truth остаётся `tags`;
- последовательность relation members не всегда является линейной навигационной цепью (особенно multipolygon озера);
- Overpass way-only запрос может не получить relation-centric geometry.

## 3.5. Фактическое покрытие

Подтверждённые локальные импорты:

- Karelia;
- Leningrad Oblast;
- Vologda Oblast;
- отдельный Belomor;
- суммарно после E3.13: `455001` canonical objects, `199570` members;
- Karelia + Leningrad: `422327` unique objects, около `293 MB` входных PBF с overlap;
- Vologda PBF: `51,980,210` bytes, staged `33,728` objects, `2,103` relations, `23,059` members.

Это не Россия целиком.

## 3.6. Полнота и альтернативы

- Overpass удобен для прототипа, но нестабилен, медленен и неполон на больших bbox.
- BRouter даёт полезную геометрию, но является внешним black-box provider, иногда shore-hugging/short/bogus.
- S-57/официальные данные изучались как data pilot, но не стали production source: лицензии, неоднородность, сложная нормализация и отсутствие готового полного покрытия.
- Единый федеральный PBF рассматривался, но для экспериментов выбран набор региональных extract из-за объёма.
- Proximity seams отвергнуты как источник ложной топологии.

---

# 4. База `water-data` и PostGIS

## 4.1. Развёртывание

- PostgreSQL 16 + PostGIS 3.5;
- DB `aquaroute_water`;
- user `aquaroute`;
- host port `5433`;
- volume `aquaroute_water_pgdata`;
- init scripts `001`–`011`;
- пароль только через `water-data/.env`.

## 4.2. Таблицы

### `water.data_sources`

`id`, `source_name`, `source_version`, `imported_at`, `notes`; индекс по `source_name`.

### `water.objects`

- surrogate `id`;
- OSM identity: `osm_type`, `osm_id`, unique pair;
- `name`, normalized `water_type`;
- `geometry geometry(Geometry,4326) NOT NULL`;
- raw `tags JSONB`;
- `source`, `source_version`, `imported_at`;
- GiST geometry, B-tree water_type, GIN tags.

Это source store, не graph.

### `water.object_members`

- parent relation identity;
- `seq` (0-based);
- member type/id/role;
- unique `(parent_type,parent_id,seq)`;
- indexes по parent и member;
- сознательно без FK к `objects`, потому что partial extract допустим.

В direct-import режиме исторический importer делает replace-all members
(`DELETE` parent, затем insert). Повторный partial extract способен затереть
более полный набор. Multi-extract pipeline обязан идти через staging/merge,
где используется occurrence-aware ordered union.

### `water.import_batches`

Batch registry: key, source/version, dataset, time, status (`loaded|merging|merged|failed|archived`), notes.

### `water.staging_objects`, `water.staging_members`

Пер-batch слой перед canonical merge; FK на batch; unique identity внутри batch.

### `water.object_conflicts`

Сохраняет geometry/tags/name/water_type/member-order conflicts. Merge recommendation (`keep_canonical|take_incoming|merged`) отделена от human review (`open|accepted|rejected|deferred`). Применение решения к canonical отдельно не реализовано.

### `water.object_batch_links`

Many-to-many provenance canonical identity ← batch, роли `object|member_contrib`.

## 4.3. Views

### `water.routing_relevance`

Read-only классификация `HIGH|MEDIUM|LOW|IGNORE` по OSM tags/type:

- HIGH: locks, dams, weirs, waterfalls, primary waterways, lake/reservoir, waterway relation;
- MEDIUM: stream, river areas, route=waterway, services;
- LOW: ditch/drain/minor bodies;
- IGNORE: остальное.

Это relevance, не доказательство navigability.

### `water.routing_candidates`

Read-only candidate extract:

- `HIGH_DIRECT`;
- `MEDIUM_WATERWAY`;
- `RELATION_MEMBER`;
- `DUPLICATE_SOURCE`.

Identity-dedup строго по `(osm_type,osm_id)`, proximity/name/stitching отсутствуют. На измеренном наборе `RELATION_MEMBER` велик (`116544`), включая ring ways озёр: эти ways нельзя автоматически принять за centerline.

Полный E4.2 fingerprint: `207816` candidates =
`41992 HIGH_DIRECT + 41265 MEDIUM_WATERWAY + 116544 RELATION_MEMBER +
8015 DUPLICATE_SOURCE`; identity duplicates `0`, missing geometry `0`.
Геометрии: `175173 LINESTRING`, `30574 MULTIPOLYGON`,
`1428 MULTILINESTRING`, `619 POINT`, `22 POLYGON`.

## 4.4. CRS

- canonical storage: EPSG:4326;
- spatial длины в audit вычисляются через geography;
- Water Router переводит WGS84 в UTM EPSG:32636;
- смешивать градусы и метры запрещено.

## 4.5. Merge policy

- identity — `(osm_type,osm_id)`;
- silent overwrite запрещён;
- richer tags могут получить рекомендацию/применение `take_incoming`;
- geometry сравнивается через PostGIS;
- invalid не заменяет valid;
- richer valid geometry может победить по policy, но конфликт фиксируется;
- members объединяются по occurrences, не replace-all и не collapse duplicate;
- missing members не материализуются как placeholders;
- batch merge транзакционный и проверен на idempotency.

## 4.6. Multipolygon, islands, waterways

- outer/inner формирует libosmium area;
- inner остаётся дырой polygon/multipolygon;
- linear river/canal/fairway хранится LineString;
- waterway relation — MultiLineString members в исходном порядке;
- разрывы сохраняются;
- relation membership — отдельная source-of-truth таблица;
- canonical relation geometry считается derived/cache и может устареть.

## 4.7. Шлюзы, плотины и препятствия

- importer сохраняет их, если они water-tagged;
- E4.1 выделяет lock/dam/weir/waterfall как HIGH candidates;
- DB пока не содержит graph semantics «можно пройти/нельзя пройти»;
- шлюз не превращается автоматически в portal edge;
- это важный незавершённый слой.

## 4.8. Диагностика

Основные SQL/CLI:

- `e32_objects_smoke.sql`;
- `e33_belomor_validate.sql`;
- `e34_coverage_diag.sql`;
- `e35_relation_qa.sql`;
- `e38_multi_extract_audit.sql`;
- `e39_merge_anomaly_qa.sql`;
- `e310_conflict_review_smoke.sql`;
- `e311_water_data_inventory.sql`;
- `e312_volga_baltic_coverage.sql`;
- `e313_vologda_volga_baltic.sql`;
- `e314_vb_geometry_recon_audit.sql`;
- `e315_topology_audit.sql`;
- `e41_routing_relevance.sql`;
- `e42_routing_candidates.sql`.

## 4.9. Фактические проблемы DB

- relation `16738852` member-complete (`106/106`), но canonical geometry только первые 54 parts;
- residual gap seq `53→54`: ways `28433211→824398188`, около `8.76 km`;
- diagnostic LineMerge даёт 2 части;
- 71 из 105 соседних пар требуют логического reverse второго way;
- `92` conflicts оставались в E3.15;
- Ladoga relation complete, но sequential-chain model даёт 2106 components — ожидаемо для multipolygon;
- отсутствие FK удобно для partial extract, но требует постоянных orphan diagnostics.

---

# 5. Water Router — реализация

Все ссылки этого раздела относятся к Git ref `80e9a27`, если не сказано иначе.

## 5.1. Подготовка данных

При создании `UnifiedWaterRouter`:

1. reconstruct geometry каждого area feature;
2. project geometry в EPSG:32636;
3. построить/зарегистрировать per-area NavMesh;
4. построить corridor buffers;
5. собрать unified adjacency;
6. вычислить triangle centroids, portals, clearance costs.

Эти операции выполняются один раз для singleton FastAPI process. При каждом запросе выполняются point location, A*, reconstruction и smoothing.

## 5.2. Принадлежность точки воде

`locate_water_point(x,y)` последовательно:

1. вызывает `mesh.find_triangle` для всех area navmeshes;
2. `find_triangle` строит `Polygon(t.vertices)` и проверяет `covers(point)`;
3. затем проверяет corridor `buffer_polygon.covers(point)`;
4. если ничего не найдено — `OUTSIDE_WATER`.

Плюс: land/island не snap.  
Минус: линейный scan всех triangles; spatial index отсутствует.

## 5.3. WaterFeatureGraph

Вершины:

- area relation/closed way;
- waterway relation;
- linear way как connector/evidence согласно правилам;
- boundary way multipolygon не считается centerline.

Рёбра создаются только при одном из доказательств:

```text
SHARED_NODE:
  boundary/node identity совпадает

SHARED_WAY:
  relations содержат один и тот же way id

RELATION_ROLE:
  member входит в relation с inner/outer/другой ролью

ENDPOINT_ON_POLYGON:
  nds[0] или nds[-1] линейного waterway совпадает с node polygon boundary
```

Каждое edge evidence содержит concrete `osmId`/`osmType`. Waterway skip-cliques запрещены: промежуточный водный объект нельзя пропустить прямым ребром.

## 5.4. Corridors

Линейный waterway превращается в metric centerline и buffer polygon по ширине/дефолту. Его endpoints становятся `corr_end`; centerline coordinates используются при reconstruction. Связь с area разрешается только на доказанном endpoint/boundary portal, не по buffer proximity.

## 5.5. CDT NavMesh

Для каждого Polygon/MultiPolygon:

1. WGS84 → `EPSG:32636`;
2. optional topology-preserving simplify;
3. invalid geometry → `buffer(0)`;
4. `shapely.constrained_delaunay_triangles(poly)`;
5. triangle принимается, если `poly.covers(centroid)`, поэтому inner holes исключены;
6. triangle edges canonicalized/rounded;
7. общая грань ровно двух triangles образует dual edge.

Steiner refinement:

- `MAX_TRI_EDGE_M = 400`;
- long edges делятся midpoint;
- shared edge получает один и тот же midpoint;
- случаи 1/2/3 long edges обрабатываются отдельно;
- максимум 24 passes;
- synthetic tests без projection по умолчанию не refine.

Ограничение фактически на длину ребра, а не на circumdiameter/area.

## 5.6. Unified graph

Состояния:

- `("tri", area_key, tri_id)`;
- `("osm_node", node_id)`;
- `("corr_end", corridor_key, 0|1)`.

Рёбра:

- dual triangle adjacency;
- area boundary portals;
- endpoint connectors;
- corridor traversal;
- OSM topology transitions.

## 5.7. A*

Для start/goal:

- start attached к containing triangle centroid/corridor ends;
- goal аналогично;
- queue item `(f,g,counter,state)`;
- heuristic:

\[
h(n)=\sqrt{(x_n-x_B)^2+(y_n-y_B)^2}
\]

- update:

\[
g'(v)=g(u)+w(u,v), \quad f(v)=g'(v)+h(v)
\]

- поиск завершается, когда минимальный `f` уже не лучше найденного goal total.

Heuristic евклидова. Но при clearance-weighted edges она остаётся admissible, поскольку factor ≥ 1 и edge cost не меньше метрической длины для dual edges.

## 5.8. Clearance Cost

Для centroid triangle:

\[
d=\operatorname{distance}(centroid,\ water.boundary)
\]

\[
f(d)=1+\frac{K}{d+1}, \quad K=100
\]

Для dual edge между centroids A/B:

\[
w = length(A,B)\cdot\frac{f(d_A)+f(d_B)}{2}
\]

Следствия:

- у берега стоимость резко выше;
- на открытой воде factor приближается к 1;
- это не hard clearance: узкий проход не запрещается, только дорожает;
- centroid clearance не гарантирует clearance всей лодки/сегмента.

## 5.9. Reconstruction и funnel

Из `came_from` строится `state_chain`. Для каждого непрерывного triangle run:

1. если entry→exit видим внутри area polygon — прямой сегмент;
2. иначе greedy LOS по triangle centroids;
3. иначе Simple Stupid Funnel по ordered shared portals.

Corridor run идёт по centerline.

## 5.10. Global LOS и касательные

После объединения sleeves вызывается `vertex_string_pull(water_union, coords_xy)`.

Stable алгоритм:

```text
current = A
while current != B:
    if has_open_goal_los(current, B):
        append B; stop
    island = first inner-hole intersected by chord current→B,
             близкий к seed A* path
    if island:
        candidates = visible forward supporting vertices
        side = сторона, выбранная seed A*
        choose candidate on that side, closest to direct chord
        current = candidate
    else:
        current = farthest visible seed waypoint
fallback = old greedy LOS
```

Supporting vertex: два соседних ring vertices находятся по одну сторону луча origin→vertex.

Пороговые значения:

- island должен быть не дальше `500 m` от A* seed;
- `_homotopy_side` игнорирует отклонение менее `5 m`;
- seed point ближе `75 m` к boundary пропускается;
- `OPEN_SHORE_CLIP_M = 250 m`: outer-shore leftover короче порога считается open water;
- inner holes всегда block.

Последний пункт — известный safety debt: линия может срезать внешний мыс.

## 5.11. Проверка суши

- strict `has_line_of_sight`: `water.covers(LineString)`;
- local sleeve LOS использует strict covers;
- island tangents используют strict visibility до vertex;
- stable `has_open_goal_los` допускает outer-shore clip до 250 m;
- поэтому глобальный результат **не имеет строгой гарантии** «каждый сегмент в воде».

## 5.12. Optimality

A* оптимален только относительно построенного weighted graph при неотрицательных весах и корректной эвристике. Финальный string pull меняет геометрию после поиска и:

- обычно сокращает путь;
- не оптимизирует clearance cost;
- может нарушить topology/safety;
- не доказывает глобальный shortest path в continuous free space.

## 5.13. API

`POST /api/route`:

```json
{
  "start": [33.0, 57.0],
  "end": [33.2, 57.1],
  "includeMesh": true
}
```

Ответ содержит status, length, coordinates, visited features/corridors/triangles и GeoJSON route; mesh polygons добавляются при `includeMesh`.

Host/port:

- `WATER_ROUTER_HOST`, default `0.0.0.0`;
- `WATER_ROUTER_PORT`, default `8000`.

---

# 6. Все известные нерешённые проблемы

## 6.1. Критические и высокие

### P1. Stable Global Goal LoS может пересечь внешний мыс

- **Проявление:** финальный сегмент у Подолища делает зигзаг или срезает берег.
- **Где:** `80e9a27:water-data/research/water_topology/route.py`, `has_open_goal_los`, `vertex_string_pull`.
- **Воспроизведение:** визуальный маршрут A→B на Селигере из последних экспериментов; точные lon/lat в диалоге не были зафиксированы.
- **Ожидание:** касательная вокруг каждого мыса, затем прямая к B.
- **Факт:** stable версия допускает до 250 m outer-shore leftover.
- **Причина:** `OPEN_SHORE_CLIP_M=250` сознательно игнорирует короткое пересечение внешней суши.
- **Что пробовали:** полностью убрать допуск и добавить outer shell tangents.
- **Побочный эффект:** хаотическое метание, петли и самопересечения.
- **Статус:** строгая правка откатана; small zigzag/safety debt принят временно.
- **Направление:** не эвристический walk по vertices, а visibility graph по obstacle vertices с exact segment-in-free-space и Dijkstra/A*, либо funnel по корректному polygonal corridor.
- **Приоритет:** Critical для реальной навигации, High для research demo.

### P2. Post-smoothing не сохраняет стоимость/гомотопию A*

- **Проявление:** A* выбрал безопасную сторону/clearance, а global pull строит другой chord.
- **Где:** `vertex_string_pull` после reconstruction.
- **Причина:** smoothing знает только `water_union`, seed и heuristics; weighted graph constraints не являются hard constraints.
- **Статус:** открыто.
- **Решение:** сохранять corridor/homotopy constraints и проверять каждый proposed shortcut против obstacle set и allowed sleeve union.
- **Приоритет:** High.

### P3. Нет строгой модели outer shoreline obstacles

- **Проявление:** inner islands обрабатываются как rings; outer capes stable алгоритм не обходит корректно.
- **Причина:** tangent search изначально построен только по `_hole_rings`.
- **Неудачная попытка:** PR #102 добавил shell rings без robust ordering/visibility graph.
- **Приоритет:** High.

### P4. Шлюзы/плотины не моделируются end-to-end

- **Проявление:** наличие HIGH candidate в DB не означает graph portal; маршрут может не знать legal passage.
- **Где:** разрыв между E4.2 views и routing engines.
- **Статус:** data classification есть, routing semantics нет.
- **Решение:** typed portal/barrier model с provenance, direction, dimensions, operating status.
- **Приоритет:** Critical для production inland.

### P5. `water-data` не подключена к маршрутизатору

- **Проявление:** 455k объектов и candidate views не питают production graph.
- **Причина:** DB этап сознательно изолирован.
- **Статус:** архитектурный gap.
- **Решение:** immutable graph build job из candidate snapshot с version/provenance и отдельным runtime index.
- **Приоритет:** High.

## 6.2. Данные и топология

### P6. Volga–Baltic — residual 8.76 km gap

- relation `16738852`;
- полный список members `106/106`;
- разрыв seq 53→54, ways `28433211→824398188`;
- canonical relation geometry устарела (54 parts);
- LineMerge даёт 2 components;
- нельзя закрывать synthetic seam без доказательства.

### P7. Relation geometry может быть stale

Merge policy сохраняет richer canonical, но member set расширяется. Код, читающий только `objects.geometry`, получает неполную географию. Source of truth должен быть `object_members` + member geometry.

### P8. Multipolygon relation не является ordered centerline

Ladoga `21149039` имеет `10364/10364` members, но sequential audit даёт 2106 components. Это не ошибка данных само по себе; ошибка — применять waterway-chain semantics к lake multipolygon.

### P9. Partial extracts

Member может:

- присутствовать в relation list;
- отсутствовать как object;
- иметь неполную geometry на boundary extract.

No-FK design это допускает, но downstream обязан учитывать completeness.

### P10. Routing candidate over-inclusion

`RELATION_MEMBER` включает lake ring ways. Их нельзя использовать как centerlines, иначе граф пойдёт вдоль береговой линии/создаст ложную topology.

### P11. OSM navigability неполна

Теги не гарантируют глубину, сезонность, режим шлюза, ограничения судна. Наличие waterway — physical hint, не legal/safe navigation.

## 6.3. Production legacy routing

### P12. BRouter — внешний и неоднозначный

- watchdog на long routes;
- bogus-short/shore-hugging geometry;
- зависимость от публичного сервиса;
- hand-authored vias и repairs;
- нет SLA и version pin server profile.

### P13. Overpass latency/failure

VG-mid: около 16.6 s, из которых пустой Overpass fallback около 16 s. Preflight не нашёл надёжного предиктора полезности.

### P14. Long spans

Для span >120 km Overpass часто пропускается; segmented routing default off. Маршрут может не найтись при наличии реального пути.

### P15. Manual geographic rules

`routing-rules.ts` содержит basin/corridor checks, via chains и repairs. Они улучшают известные маршруты, но:

- плохо масштабируются;
- трудно доказать корректность;
- могут давать конфликтующие правила;
- не заменяют topology graph.

### P16. Hybrid WaterGraph не production

Флаг off по умолчанию. N06 требует fallback из-за terminal bind 23.9 km >10 km. VG-mid не имеет Volga↔Akhtuba evidence. Нельзя просто включить default.

## 6.4. Производительность/реализация Water Router

### P17. Linear point location

`find_triangle` перебирает все triangles и каждый раз создаёт Shapely Polygon. На Russia-scale неприемлемо.

Решение: STRtree/R-tree, prepared polygons, tile partition.

### P18. Graph/NavMesh строится при старте

Нет сериализованного versioned artifact. FastAPI singleton экономит per-request, но startup и RAM растут с coverage.

### P19. Global `water_union`

Union всех area/corridor geometries дорог и может менять topology на касаниях/overlap. Нужен scoped union только visited component/corridor.

### P20. Python dependency reproducibility

Только minimum versions, нет exact lock/hash. Shapely behavior может меняться.

### P21. Fixed UTM zone

EPSG:32636 подходит Селигеру, но не всей России/миру. Для большой территории нужна regional tiling/projection policy.

### P22. Steiner growth

400 m cap резко увеличивает triangles на больших водоёмах; upper bound по total triangles отсутствует.

## 6.5. Тестовые пробелы, обнаруженные аудитом

1. Нет property-test: каждый output segment покрыт water polygon.
2. Нет assertion на отсутствие self-intersection.
3. Нет fixed coordinate regression для Подолища/острова 011.
4. Seliger tests выбирают triangles по индексам (`triangles[10]`, `[50]`), что хрупко при retriangulation.
5. Нет benchmark threshold на route latency/RAM для Water Router.
6. Нет differential test stable vs strict PR #102.
7. API tests используют stub router, а не production fixture end-to-end HTTP.
8. Нет concurrency/load test singleton.
9. Нет test для MultiPolygon cross-zone.
10. Нет test, что post-smoothing не ухудшает clearance/homotopy.
11. Production presets — human hints, не CI assertions.
12. Нет CI, разворачивающего PostGIS и проверяющего полный import→views pipeline на малом PBF.

---

# 7. История неудачных решений и выводы

## 7.1. Proximity connectivity

- **Идея:** соединять близкие water features.
- **Проблема:** ложные переходы через сушу и между соседними несвязанными водоёмами.
- **Решение:** запрещено; только OSM identity/evidence.

## 7.2. Synthetic seams / длинные chords

- давали route там, где данных не хватало;
- ломали физическую достоверность;
- особенно опасны Volga↔Akhtuba и terminal-to-mask;
- заменены статусом DATA_GAP/NEEDS_DATA.

## 7.3. Binary narrowness penalty

- **Коммит:** `99d855e`.
- **Идея:** множитель 2.0 возле islands.
- **Результат:** route уходил в другие узкие/неестественные проходы.
- **Замена:** continuous clearance cost `10b27d0`.

## 7.4. LOS только внутри sleeves

- исправлял локальные кинки;
- не убирал излом после острова между sleeves/OSM states;
- заменён global LOS (`7067b5f`).

## 7.5. Global LOS по centroids

- не мог «придумать» касательную вершину острова;
- после острова оставался mid-lake kink;
- Steiner уменьшил, но не устранил причину.

## 7.6. Steiner refinement

- **Коммит:** `6a5bce5`;
- cap 400 m улучшил равномерность;
- не устранил topology post-smoothing;
- вывод: mesh resolution и continuous shortest-path geometry — разные задачи.

## 7.7. Vertex-based island tangent

- **Коммит:** `bce29f1`;
- устранил часть centroid kink;
- работал для inner island;
- не имел robust модели outer capes;
- оставил эвристики side/nearest chord/seed distance.

## 7.8. Outer-shore tolerance 75→250 m

- **Коммиты:** `bb17318`, `80e9a27`;
- убрал прилипание к первому мысу;
- позволил срезать второй мыс по суше;
- это стабильная, но не safety-complete версия.

## 7.9. Strict outer shell tangents

- **Коммит:** `3b583ca`, PR #102;
- любое пересечение суши стало obstacle;
- outer shell vertices добавлены в tangent walker;
- фактический результат: route хаотично метался и пересекал себя;
- причина: локальный greedy vertex walk не является visibility graph shortest path; shell orientation, multiple intersections и candidate ordering не обеспечивают progress/acyclicity;
- откат `66c0b02`, дерево снова `80e9a27`.

## 7.10. BRouter long monolith vs segmentation

- monolith иногда работает быстро, иногда watchdog/fail;
- segmentation может внести seam failures;
- feature flag остался off;
- вывод: segment joints должны быть water-aware и валидироваться как целый path.

## 7.11. WaterGraph universal seam

- разные topology gaps требуют разных доказательств;
- единый threshold признан unsafe;
- E2.4 ввёл typed connection/provenance, confirmed connections могли быть пустыми.

## 7.12. Canonical geometry overwrite

- автоматическое принятие incoming geometry могло ухудшить richer object;
- `keep_canonical` сохранил auditability, но оставил stale relation geometry;
- вывод: relation rebuild должен быть отдельной явной materialization policy.

## 7.13. Повторявшаяся ошибка

Попытки исправить локальную геометрию локальной эвристикой:

- via point;
- penalty;
- nearest visible vertex;
- shore tolerance;
- shell tangent.

Они улучшали один маршрут и ухудшали другой. Для продолжения нужен формальный obstacle/corridor algorithm и regression corpus, а не следующий порог.

## 7.14. Длинный Селигер→Вохма как ранний урок

Пользовательский маршрут `(33.080173,57.438374) →
(46.731219,59.404186)` выявил предел ручных via:

- one-shot BRouter мог падать watchdog, повторный запрос иногда работал;
- удачный historical route: около `2287 km`, тысячи точек;
- геодезическое разбиение давало до `4449 km`;
- route заходил в Соть, Черёмуху, Ить и другие неверные arms;
- ошибались устья Ветлуги/Вохмы, Селижаровка и границы reservoir/locks.

Вывод: ручное наращивание via не заменяет доказуемую топологию.

---

# 8. Селигер

## 8.1. Основные объекты

| Объект | OSM ID | Роль |
|---|---:|---|
| Селигер | relation `399081` | seed water multipolygon, 2 outer, 137 inner |
| Полоновка | relation `1203668` | соединение частей Селигера |
| Княжа | way `81753515` | area в цепи к Серемо |
| Серемо | relation `9617478` | соседнее озеро |
| далее | relations `9617480`, `9617479`, `18072605` | chain к Княжке |
| Белое Южное | way `20542134` | тест через canal |
| canal connector | way `167688573` | тестовый corridor |
| Полонец | relation `1236637` | рядом, но disconnected |
| Хачин | inner way `30171650` | land/island negative test |

Пользовательские labels NORTH-INNER-010/011 относятся к проблемным островам визуального маршрута; точные OSM way IDs в доступной истории не закреплены.

OSM audit relation `399081`: 293 members (`115 outer`, `178 inner`);
reconstructed navigation geometry в fixture — 2 polygon parts и 137
непустых holes. Эти числа различаются, потому что raw member count не равен
числу успешно реконструированных колец.

## 8.2. Подтверждённая topology

- `r399081 → r1203668` через реальную OSM connectivity;
- `r399081 → w81753515 → r9617478`;
- полный regression chain до `r18072605`;
- Polonets рядом, но route должен вернуть `NO_PATH`;
- Хачин — land, должен вернуть `OUTSIDE_WATER`.

Конкретные evidence из topology audit:

- Seliger↔Knyazha: nodes `220277673`, `952396939`, `952397004`;
- Knyazha↔Seremo: `220278932`, `749439906`, `952397092`;
- Selizharovka relation `379295` ↔ Seliger: endpoint node `247941768`,
  member way `28838371`;
- debug contour `SOUTH-INNER-016`: OSM way `31057309`.

## 8.3. Эксперименты

1. OSM water model audit.
2. WaterFeatureGraph только по 4 evidence types.
3. CDT in EPSG:32636.
4. Unified A* + corridors + funnel.
5. Local LOS.
6. Binary island penalty.
7. Continuous clearance cost.
8. Global LOS.
9. Mesh debug.
10. Steiner 400 m.
11. Vertex island tangents.
12. Outer-shore goal tolerance.
13. Strict shell tangent — rollback.

## 8.4. Эталонные regression cases

- south part → north part across Polonovka: `OK`, >10 km;
- within Seliger around islands: `OK`, line avoids inner land;
- Seliger → Knyazha → Seremo: ordered feature chain;
- full chain to Knyazhka;
- Seliger → canal → Beloe Yuzhnoe;
- point on Khachin → `OUTSIDE_WATER`;
- Seliger → Polonets → `NO_PATH`.

Большинство Seliger e2e tests используют triangle centroids, а не фиксированные user lon/lat. Это мешает передать точный визуальный route A/B.

## 8.5. Последнее состояние

Stable `80e9a27`:

- A* и clearance работают;
- 400 m mesh работает;
- island vertex tangent работает на synthetic regression;
- остаётся небольшой kink у внешнего мыса;
- outer-shore clip до 250 m потенциально режет сушу;
- строгая попытка исправления вызвала loops/self-intersection и откатана.

---

# 9. Беломор и Волго-Балт

## 9.1. Беломор

### Данные

- relation `9909116`;
- `29/29` members;
- geometrically continuous;
- max best-gap 0 m;
- canonical length = member collect length `216,963.1 m`.

### Production/historical

- полный corridor A `(34.82,62.86)` → B `(34.77,64.52)`;
- historical result ~`215.852 km`, ~`365 ms`, BRouter Phase B;
- WaterGraph relation-aware result ~`217.031 km`;
- E2.15 hybrid pilot selected WaterGraph: attempt ~32 ms, E2E ~37 ms.

### Проблемы

- старый fixture/bbox пропускал western swing relation (около 34.2–34.31E);
- fixture DATA_GAP был ingest artifact, не доказанный OSM gap;
- lock staircase Povenets↔Belomorsk не моделируется как first-class portal graph;
- BRouter success не доказывает legal lock passage;
- relation geometry recovery существует в fixtures, но production DB→graph pipeline отсутствует.

## 9.2. Волго-Балт

### Данные

- relation `16738852`;
- Karelia+Leningrad: `54/106`;
- после Vologda: `106/106`;
- все 106 member geometries valid LINESTRING EPSG:4326;
- member sum ~852.6 km;
- canonical relation geometry ~456.6 km, stale;
- one residual gap ~8.76 km;
- 2 diagnostic components.

### Шлюзы/гидротехника

Knowledge/fairway/vias существуют в legacy frontend, но PostGIS relation audit не создаёт navigable lock graph. Candidate classification HIGH — только начало работы.

### Почему сквозной graph route не гарантирован

1. member completeness ≠ geometric continuity;
2. residual gap нельзя закрыть без evidence;
3. direction/orientation требует нормализации;
4. canonical geometry partial;
5. lock passage semantics отсутствуют;
6. DB candidates не подключены к graph builder;
7. vessel restrictions не моделируются.

---

# 10. Производительность и масштабирование

## 10.1. Измеренные production/WaterGraph числа

| Сценарий | Результат |
|---|---|
| Belomor legacy | ~365–391 ms |
| Belomor WaterGraph build/search | ~20–37 ms |
| Belomor warm BRouter cache | ~11 ms legacy |
| N08 hybrid WaterGraph | attempt/E2E ~214/215 ms |
| N06 hybrid fallback | ~111 ms WG attempt, ~3628 ms E2E |
| VG-mid legacy | ~16.6 s; пустой Overpass tail |
| VG-mid hybrid pilot | ~64 s WG attempt, ~81 s E2E in saved run |
| Phase C itself | ~3–4 ms in diagnostic |
| BRouter Phase B typical diagnostic | ~0.8–0.9 s |

Измерения относятся к разным этапам/средам; сравнивать их как единый benchmark нельзя.

## 10.2. Water Router

Подтверждённые structural metrics:

- Seliger NavMesh >10,000 triangles (тест);
- max edge ≤401 m test tolerance.

Измерение на `80e9a27` в среде аудита (worktree, не production):

- unittest: 94 cases, ran 89, 1 skipped, SUCCESS, 59.56 s, MAXRSS ~476 MB;
- router init 12.17 s;
- 36 area meshes, 36 704 triangles, 45 850 dual edges;
- Селигер `r399081`: 2 parts, 137 holes, 30 908 triangles, 38 468 dual;
- graph: 37 nodes / 47 edges (SHARED_NODE 23, ENDPOINT_ON_POLYGON 14, RELATION_ROLE 7, SHARED_WAY 3);
- centroid-proxy smoke (не golden GeoJSON): south-north 11.97 s / 82.0 km; around 0.39 s / 13.3 km; seremo 7.26 s / **535.5 km** (патологический выбор centroids);
- MAXRSS smoke ~186 MB.

Исторический test run в диалоге (другая сессия):

- synthetic route suite: ~0.01 s;
- Seliger e2e suite после tangent work: ~38 s.

## 10.3. Узкие места

### Production

- network latency BRouter/Overpass;
- repeated graph rebuild (WaterGraph cache отсутствовал);
- large masks/JSON bundles;
- candidate combinatorics;
- background polish.

### Water Router

- O(N triangles) point location;
- Shapely polygon construction per lookup;
- startup CDT/Steiner;
- union geometries;
- Python object-heavy graph;
- no graph serialization;
- no tile/region partition;
- fixed UTM zone.

## 10.4. Масштабирование

### Вся Россия

Текущая монолитная in-memory модель не масштабируется:

- площадь и number of CDT triangles взорвутся при 400 m cap;
- single EPSG:32636 неверен за пределами зоны;
- startup станет долгим;
- RAM — миллионы Python tuples/Polygon;
- point scan неприемлем.

Нужно:

- regional partitions/tiles;
- projected CRS per region;
- offline graph build;
- persisted compact graph;
- R-tree/STRtree;
- lazy loading visited tiles;
- hierarchy для rivers/canals vs local NavMesh;
- versioned data snapshots.

### Весь мир

Нужны отдельные sea/inland layers, maritime graph и regional inland graphs; global continuous CDT нецелесообразен.

---

# 11. Тестирование

## 11.1. Таблица известных ручных/benchmark маршрутов

`Время` — исторические значения, если сохранены.

| Название | A | B | Ожидание | Факт | Время | Статус/проблема |
|---|---|---|---|---|---:|---|
| L01 Rybinsk mid-pool | 38.1,58.4 | 38.6,58.35 | OK lake | preset hint | неизвестно | manual |
| L05 Cheboksary pool | 45.45,56.35 | 47.25,56.14 | OK | preset hint | неизвестно | manual |
| L07 Kuibyshev→Tolyatti | 49.0,55.75 | 49.4,53.55 | OK | historically Phase A | ~530 ms sample | long lake |
| L14 Rybinsk→lock | 38.4,58.3 | 38.72,58.05 | OK | preset hint | неизвестно | lock vicinity |
| R01 Myshkin→Rybinsk | 38.4516,57.7847 | 38.8559,58.049 | OK | preset hint | неизвестно | river/reservoir |
| R03 Ilmen | 31.15,58.3 | 31.55,58.28 | OK | preset hint | неизвестно | open lake |
| L2 Kuibyshev | 49.1,55.4 | 49.2,55.1 | OK | probably working | неизвестно | mask |
| N06 Kuibyshev S | 48.9,54.7 | 49.1,54.35 | flaky | legacy OK, WG unbound | ~3.15–3.63 s | B snap 23.9 km |
| N08 Kuibyshev north | 49.05,55.75 | 48.45,55.82 | flaky | OK | ~0.215–0.567 s | WG works |
| N11 Uglich | 38.33,57.53 | 38.55,57.75 | unknown | unknown | неизвестно | manual |
| X3 Cheboksary→Vetluga | 47.25,56.15 | 45.9,56.85 | fail expected | flaky/NO_EVIDENCE | ~347 ms one sample | incomplete stem |
| STEM wrong arm | 45.5,56.2 | 45.05,56.35 | reject | expected fail | неизвестно | safety |
| VETL | 44.0,56.33 | 45.05,56.15 | reject | expected fail | неизвестно | endpoints/stem |
| X2/DAM | 38.8559,58.049 | 38.4,58.55 | reject | expected fail | неизвестно | dam crest |
| R02 Oka | 36.275,54.514 | 37.415,54.916 | unknown | unknown | неизвестно | sparse evidence |
| R04 Don | 39.7,47.25 | 40.15,47.55 | unknown | unknown | неизвестно | sparse evidence |
| VG-mid (E2.2 committed) | 44.52,48.7 | 46.1,47.2 | route desired | FAIL snap_empty | ~16.6 s legacy | no evidence Volga↔Akhtuba |
| VG-mid (другая docs-таблица) | 45.9,47.75 | 46.95,47.0 | route desired | FAIL | см. выше | **не путать с E2.2 вариантом** |
| VG-D | 44.52,48.7 | 48.02,46.36 | OK | OK | ~0.33–0.70 s | |
| Belomor full | 34.82,62.86 | 34.77,64.52 | OK | OK | ~0.365 s legacy; 0.037 s pilot | lock semantics absent |
| Seliger south-to-north | 32.98807923,57.13429050 | 33.06357503,57.48431704 | via Polonovka | OK 47.8 km / 109 pts | неизвестно (golden GeoJSON) | Water Router `80e9a27` |
| Seliger knyazha-seremo | 32.99317973,57.13333863 | 33.21847862,57.29357252 | OSM chain | OK 32.4 km / 88 pts | неизвестно | Water Router |
| Seliger cape/011 visual | не сохранено | не сохранено | natural tangent | small cape kink | неизвестно | visual only |
| Seliger→Vokhma | 33.080173,57.438374 | 46.731219,59.404186 | inland corridor | bundled 2286.932 km | historical ~2.5 s sample | legacy, не WR |

## 11.2. Water Router automatic tests

### Synthetic

- outside land/island → `OUTSIDE_WATER`;
- route around rectangular island;
- open-water LOS straight;
- vertex tangent uses island corner;
- outer cape tolerance behavior;
- clearance factor/dual weight formula;
- cross-corridor route;
- disconnected → `NO_PATH`.

### Seliger fixture

- CDT and dual graph metrics;
- 400 m edge cap;
- neighbor path;
- south→north via Polonovka;
- route around islands;
- Seliger→Knyazha→Seremo;
- full chain;
- canal→Beloe;
- Khachin land reject;
- Polonets disconnected.

### API

- request parsing;
- status/GeoJSON;
- mesh feature generation;
- errors.

## 11.3. Что проверяется автоматически

- statuses;
- feature order;
- line does not intersect shrunken synthetic island interior;
- distance rough bounds;
- mesh metrics;
- edge weights;
- max edge;
- endpoint chain membership.

## 11.4. Что проверялось только визуально

- естественность поворота у острова 011;
- kink в центре Селигера;
- прилипание к мысу Подолища;
- срез второго мыса;
- хаос/self-intersection PR #102;
- качество mesh overlay;
- exact user A/B.

## 11.5. Команды

Frontend:

```bash
cd sea-map
npm ci
npm test
npm run build
npm run bench:e16
npm run bench:e17
npm run bench:e22
npm run bench:e211
npm run bench:e212
npm run bench:e213
npm run bench:e214
npm run bench:e215
```

Stable Water Router:

```bash
cd water-data/research
PYTHONPATH=. python3 -m unittest discover -s tests -v
PYTHONPATH=. python3 -m unittest tests.test_route -v
PYTHONPATH=. python3 -m unittest tests.test_build_navmesh -v
```

PostGIS:

```bash
cd water-data
docker compose exec -T db psql -U aquaroute -d aquaroute_water \
  < db/smoke/e42_routing_candidates.sql
python3 ingest/e315_topology_audit.py --relation 16738852
```

Frontend verification на дереве E4.2 в этой среде (`npm ci && npm test`):

- 396 tests, 393 passed, **3 failed by timeout** (`e210` 5 s, `e213` Belomor/VG-mid 60 s);
- **Гипотеза:** зависимость от внешнего BRouter/сети, не логический регресс;
- `npm audit`: 7 vulnerabilities (1 critical vite/launch-editor, 2 high nanoid/source-map-js, 4 moderate). Не исправлялось.

Water Router unittest на `80e9a27` в этой среде: SUCCESS (см. §10.2).
Тяжёлый PBF import и мутации PostGIS не запускались.

---

# 12. Критический аудит архитектуры

## 12.1. Технически обосновано

- строгая OSM identity/provenance;
- отсутствие proximity joins;
- staging + conflicts;
- separation source data / graph / UI;
- metric projection перед geometry;
- holes в CDT;
- A* + funnel;
- continuous clearance cost лучше binary penalty;
- safety/hydro validation после provider;
- WaterGraph pilot за флагом и fallback;
- DATA_GAP вместо invented seam.

## 12.2. Спорно

- большое число ручных vias/region predicates;
- outer-shore 250 m tolerance;
- global vertex walker без formal visibility graph;
- fixed 400 m mesh cap;
- fixed UTM;
- mixed responsibilities в `waterways.ts` (~тысячи строк);
- JSON masks/data baked в frontend;
- public external services как runtime dependency;
- relation geometry и members имеют разные freshness semantics.

## 12.3. Возможные фундаментальные ошибки

1. Continuous free-space navigation сведена к centroid graph, затем исправляется heuristic smoothing.
2. Safety рассматривается после provider, а не является constraint поиска.
3. River centerline и areal open-water mesh живут в разных моделях с ad-hoc bridging.
4. Data store не имеет versioned graph materialization.
5. Navigability смешивается с physical water presence.
6. Масштабирование не заложено в research router.

## 12.4. Инвариант OSM identity

В `water-data` соблюдается. В Water Router graph — соблюдается по четырём evidence types. В production legacy есть ручные vias/repairs и mask/candidate snapping: они не являются OSM identity topology и должны оставаться явно помеченным legacy knowledge, а не выдаваться за доказанный graph.

## 12.5. False positive/false negative connectivity

- false positive риск: proximity/mask binding/manual vias/outer-shore tolerance;
- false negative риск: partial extracts, relation geometry not fetched, endpoint mismatch, locks not modeled, relation member orientation, strict no-seam policy.

## 12.6. Гарантии

- **Нет**, stable Water Router не гарантирует отсутствие land crossing из-за 250 m Goal LoS.
- **Нет**, post-smoothing может испортить корректный A* corridor.
- **Нет**, путь не гарантирован при наличии физического маршрута: graph может быть неполон.
- **Да**, A* на построенном graph найдёт minimum graph cost при корректном adjacency/heuristic.
- **Да**, point outside all triangles/corridors не snap в research router.

## 12.7. Что сохранить

- provenance schema и batch/conflict workflow;
- four OSM evidence contract;
- diagnostics corpus;
- test presets/RouteTrace;
- separation routing/display geometry;
- clearance formula как optional soft cost;
- fixture-based deterministic tests;
- Hybrid fallback architecture.

## 12.8. Что переработать

- `waterways.ts` декомпозировать;
- заменить heuristic vertex string pull на formal visibility/corridor method;
- построить offline, versioned, partitioned graph artifacts;
- добавить explicit lock/barrier model;
- spatial indexing;
- projection tiling;
- строгую segment safety property;
- сделать database candidate → graph build воспроизводимым pipeline.

---

# 13. Текущая точка остановки

## 13.1. Последняя конкретная задача

На Селигере устраняли зигзаг у внешнего мыса после внедрения island vertex string pulling.

Хронология:

1. стабильный `80e9a27`: outer clip tolerance 250 m;
2. обнаружено, что второй мыс режется по суше;
3. пользователь потребовал любое пересечение считать obstacle;
4. PR #102 (`3b583ca`) добавил outer shell tangent и 20 m endpoint slop;
5. визуально route стал хаотично метаться и пересекать себя;
6. пользователь потребовал остановиться и откатить;
7. revert `66c0b02`: дерево снова равно `80e9a27`.

## 13.2. Что сейчас неправильно

- небольшой зигзаг/прилипание у Подолища остаётся;
- 250 m allowance может срезать внешний берег;
- strict shell version не пригодна;
- нет fixed coordinate regression.

## 13.3. Главное препятствие

Локальный greedy tangent selection недостаточен для сложной outer boundary. Нужна формальная модель visibility/corridor, а не ещё один tolerance.

## 13.4. Следующий разумный шаг

Не менять production. Создать отдельный эксперимент:

1. сохранить exact A/B и expected GeoJSON;
2. извлечь visited water polygon obstacles;
3. построить visibility graph: A, B, relevant reflex/support vertices;
4. edge разрешать только при strict `water.covers(segment)`;
5. shortest path с clearance-aware secondary objective;
6. property checks: no land crossing, no self-intersection, progress;
7. сравнить со stable output;
8. только после corpus из нескольких водоёмов решать об интеграции.

## 13.5. Непроверенные гипотезы

- visibility graph решит оба мыса без loops;
- ограничение candidates visited sleeve/near chord удержит performance;
- exact robust predicates Shapely достаточно стабильны на UTM;
- A* homotopy side можно сохранить как corridor restriction, а не heuristic sign.

## 13.6. Открытые вопросы

- координаты последнего визуального A/B у Подолища/острова 011 (golden GeoJSON в `handover/testdata/` — другие маршруты);
- OSM ID обоих мысов/острова 011;
- требуемая минимальная дистанция от берега и модель судна;
- допустимо ли касание boundary;
- нужен ли shortest-distance или safest-clearance objective;
- как моделировать B на берегу;
- когда и как объединять E4 PostGIS с Water Router.

---

# 14. Запуск проекта на чистом компьютере

## 14.1. ПО

- Git;
- Node.js 22.x (проект engine не pin, эта версия проверена средой);
- npm 10.x;
- Python 3.11/3.12;
- Docker + Compose v2;
- для research: GEOS-compatible Shapely wheel, PyProj;
- интернет для tiles/BRouter/Overpass и PBF downloads.

## 14.2. Frontend

```bash
git clone <repo-url>
cd my-first-project/sea-map
npm ci
cp .env.example .env.local
# VITE_CARTO_API_KEY необязателен
npm run dev -- --host 0.0.0.0
```

URL:

- `http://localhost:5173/`;
- `?wg=1` — Hybrid WaterGraph pilot;
- `?demo=...` — hidden presets согласно коду.

Production preview:

```bash
npm run build
npm run preview -- --host 0.0.0.0 --port 4173
```

## 14.3. PostGIS

```bash
cd water-data
cp .env.example .env
# заменить только локальный пароль
docker compose config
docker compose up -d
docker compose ps
```

Connection:

```text
host=127.0.0.1
port=5433
db=aquaroute_water
user=aquaroute
password=$POSTGRES_PASSWORD
```

## 14.4. Импорт

Не запускать все extracts одновременно.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r ingest/requirements.txt

./ingest/download_karelia.sh
export WATER_DB_PASSWORD=...
python3 ingest/import_osm.py data/karelia_republic-latest.osm.pbf \
  --source-version osm-karelia
```

Точные CLI options проверить через `--help`: importer эволюционировал от direct canonical к staging workflows. Для multi-extract использовать `merge_staging.py`, а не ручной upsert.

## 14.5. Stable Water Router

В текущей E4.2 ветке его нет. Получить снимок:

```bash
git worktree add ../aquaroute-water-router 80e9a27
cd ../aquaroute-water-router/water-data/research
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=. python3 -m unittest discover -s tests -v
PYTHONPATH=. python3 -m water_topology.api
```

Во втором терминале:

```bash
cd ../aquaroute-water-router/sea-map
npm ci
npm run dev -- --host 0.0.0.0
```

URL:

```text
http://localhost:5173/?waterRouter=1
http://localhost:5173/?waterRouter=1&showMesh=1
```

API:

```bash
curl -X POST http://127.0.0.1:8000/api/route \
  -H 'Content-Type: application/json' \
  -d '{"start":[33.0,57.0],"end":[33.2,57.1],"includeMesh":true}'
```

## 14.6. Переменные окружения

```text
VITE_CARTO_API_KEY       optional public basemap key
POSTGRES_PASSWORD        local Postgres password
WATER_DB_HOST            default 127.0.0.1
WATER_DB_PORT            default 5433
WATER_DB_NAME            default aquaroute_water
WATER_DB_USER            default aquaroute
WATER_DB_PASSWORD        importer/merge
WATER_ROUTER_HOST        default 0.0.0.0
WATER_ROUTER_PORT        default 8000
```

Не передавать секреты в CLI/commit.

## 14.7. Публичный tunnel

Quick tunnels эфемерны и дают 1033 после остановки connector. Их URL нельзя считать постоянной частью проекта:

```bash
cloudflared tunnel --url http://127.0.0.1:4173 --no-autoupdate
```

---

# 15. Архив передачи

Архив: `AQUAROUTE_SOURCE.zip` в корне репозитория.
Манифест: `HANDOVER_ARCHIVE_MANIFEST.txt`.
Сравнение веток: `BRANCH_COMPARISON.md`.
Testdata Селигера: `handover/testdata/`.

## 15.1. Состав

- snapshot текущей E4.2-ветки `d2cb7f8` без `.git`;
- этот handover, `BRANCH_COMPARISON.md`, манифест;
- `handover/testdata/` (store, golden GeoJSON, junction, validation, PROBLEM_ROUTES);
- frontend source/config/lock/tests/docs;
- PostGIS SQL/import/diagnostics/docs;
- отдельный `stable-water-router-80e9a27/` — полный tree `80e9a27`;
- отдельный `postgis-watergraph-5e84207/` — tree E9 integration pilot;
- отдельный `wrg-demo-9aad3ca/` — tree WRG demo endpoint-bind;
- Git refs перечислены в манифесте; `.git` в zip нет.

## 15.2. Исключено

| Исключение | Причина | Восстановление |
|---|---|---|
| `.git/` | 79 MB, история доступна remote | `git clone/fetch --all` |
| `node_modules/` | производное/тяжёлое | `npm ci` |
| `dist/` | производное | `npm run build` |
| `.venv/`, `__pycache__` | производное | venv + pip |
| `.env`, `.env.local` | секреты | копировать `.env.example` |
| `water-data/data/*.pbf` | тяжёлые regional extracts | `download_*.sh` |
| PostgreSQL volume/dump | большой mutable state/пароль | compose + import scripts |
| cloudflared binary/logs | platform artifact | установить отдельно |
| ephemeral tunnel URL | не source, быстро умирает | новый quick tunnel |

Tracked sample JSON/PDF/DWG включены в git-snapshot, поскольку они уже часть репозитория. Отдельные стеки (Water Router / E9 / WRG) лежат в zip как полные trees соответствующих SHA, без `.git`.

## 15.4. Контрольная сумма

Архив: `AQUAROUTE_SOURCE.zip` (~20 MiB, ~2031 файлов, `unzip -t` без ошибок).
SHA256 zip **не** вшивается внутрь архива (иначе хеш меняется). Файл рядом:

`AQUAROUTE_SOURCE.zip.sha256`

Секреты: в staging не найдено `.env` / private keys / `*.pbf`. `.env.example` допустимы.

## 15.3. Проверка архива

Перед передачей:

```bash
unzip -t AQUAROUTE_SOURCE.zip
unzip -l AQUAROUTE_SOURCE.zip
```

Поиск потенциальных секретов выполняется по именам `.env`, private key markers и типичным token patterns; `.env.example` разрешены и не должны содержать реальные значения.

---

# 16. Рекомендованный план продолжения

1. Зафиксировать baseline Git refs и не сливать экспериментальные стеки вслепую.
2. Добавить exact Seliger problem cases (coordinates + expected/actual GeoJSON).
3. Сначала property safety tests, затем новый smoother.
4. Прототип visibility graph вне production.
5. Параллельно определить graph artifact schema из `water.routing_candidates`.
6. Добавить lock/barrier semantics.
7. Разделить centerline graph и local areal NavMesh и связать их доказанными portals.
8. Ввести региональную projection/tiling policy.
9. Добавить deterministic performance corpus.
10. Только после этого обсуждать default enablement.

Главный урок проекта: отсутствие маршрута из-за неполных данных безопаснее, чем красивый маршрут по выдуманной топологии или суше.

---

# 17. Инвентарь значимых модулей

## 17.1. Frontend/runtime

| Файл/группа | Назначение |
|---|---|
| `map-boot.ts`, `map-context.ts` | быстрый boot Leaflet и общий context |
| `basemap.ts` | tile chains, timeout/failover, offline land |
| `main.ts` | UI state, waypoints, route request lifecycle, render/export |
| `hybrid.ts` | выбор sea/inland по leg |
| `waterways.ts` | основной legacy inland orchestration |
| `brouter.ts` | BRouter HTTP, splitting, via chains, repairs |
| `provider-cache.ts` | TTL cache и in-flight dedup |
| `open-lake.ts` | lake masks, point-in-water, grid A*, smoothing |
| `water-snap.ts`, `water-candidates.ts` | terminal binding/candidates |
| `validate-water-route.ts` | геометрические safety gates |
| `hydro-index.ts`, `hydro-barriers.ts`, `hydro-gate.ts` | barrier knowledge/acceptance |
| `routing-rules.ts` | региональные manual rules/vias |
| `long-span-segment.ts` | experimental segmentation >120 km |
| `phase-c-early-stop.ts`, `parallel-candidates.ts` | candidate budget/control |
| `route-geometry.ts` | routing/display dual geometry |
| `route-request-control.ts`, `route-async-generation.ts` | race/cancel protection |
| `route-trace.ts`, `route-perf-context.ts`, `route-e2e-latency.ts` | observability |
| `route-fallback-timeline.ts`, `overpass-preflight.ts` | fallback diagnostics |
| `water-graph.ts`, `water-graph-types.ts` | graph data/build/search |
| `water-graph-ingest.ts` | centerline ingestion |
| `water-graph-mask-shadow.ts` | lake mask integration experiment |
| `water-graph-topology.ts`, `water-corridor-evidence.ts` | diagnostics |
| `water-graph-connection.ts` | typed evidence/provenance model |
| `watergraph-hybrid-router.ts` | WaterGraph-first pilot |
| `relation-aware-*.ts` | relation source/recovery/shadow |
| `belomor-geometry-recovery.ts` | Belomor fixture/audit |
| `source-by-source-forensics.ts`, `ingest-coverage-audit.ts` | research forensics |
| `water-knowledge.ts` | advisory Russian water facts |
| `user-test-*.ts` | manual test UI/session/presets |
| `ports.ts`, `presets.ts` | ports/demo coordinates |

## 17.2. Water-data

| Файл | Назначение |
|---|---|
| `docker-compose.yml` | PostGIS service |
| `db/init/001_extensions.sql` | PostGIS |
| `002_schema.sql` | schema + data_sources |
| `003_objects.sql` | canonical OSM objects |
| `004_object_members.sql` | relation membership |
| `005_import_batches.sql` | batch registry |
| `006_staging.sql` | staging layer |
| `007_object_conflicts.sql` | conflicts |
| `008_object_batch_links.sql` | provenance links |
| `009_conflict_review.sql` | human review semantics |
| `010_routing_relevance.sql` | relevance view |
| `011_routing_candidates.sql` | candidate view |
| `ingest/import_osm.py` | two-pass PBF materialization |
| `ingest/merge_staging.py` | transactional canonical merge |
| `qa_incomplete_relations.py` | missing member diagnostics |
| `e310_conflict_review.py` | conflict workflow |
| `e311_inventory.py` | composition/capacity inventory |
| `e312_volga_baltic_coverage.py` | coverage audit |
| `e314_vb_geometry_recon_audit.py` | read-only reconstruction |
| `e315_topology_audit.py` | gap/components classification |
| `e38_overlap_report.py`, `e39_conflict_review.py` | multi-extract anomalies |
| `poc_*.py` | historical merge policy prototypes, не runtime |

## 17.3. Generated/bundled data

- `water-core.json`, `gvr-index.json`, `lake-mask-cache.json` — frontend bundled datasets;
- `hydro-index.json` — barrier/structure index;
- `land-110m.json` — simplified land;
- `preset-routes.json` — route presets;
- `open-russian-knowledge.json` — advisory facts;
- `docs/p/aquaroute/**` — published build artifacts, не source-of-truth;
- `sea-map/research/**` — data pilots/raw evidence, не production runtime.

---

# 18. Опорная Git-хронология

| Этап | Коммит/ветка | Смысл |
|---|---|---|
| WaterGraph foundation | `ce40bc0`, E2.0 | shadow graph, Dijkstra |
| OSM centerlines | `65dfe1d`, E2.1 | ingest foundation |
| typed connection | `32d04a5`, E2.4 | provenance, no universal seams |
| Belomor recovery | `ee12bbc`, E2.5 | real relation geometry |
| relation-aware ingest | `a8b59dd`, E2.7 | relation members |
| relation shadow | `9073756`, E2.10 | Belomor topology |
| hybrid pilot | `dcdfa99`, E2.15 | graph first, BRouter fallback |
| PostGIS foundation | `fea46b1`, E3.1 | isolated DB |
| objects schema | `4069f8d`, E3.2 | source model |
| offline importer | `5b57d8f`, E3.3 | Belomor/PBF |
| staging/merge | E3.7 stack | multi-extract provenance |
| Vologda merge | `dba996c`, E3.13 | VB 106/106 |
| topology audit | `a410b54`, E3.15 | member-source topology QA |
| relevance view | `b148dc0`, E4.1 | read-only classification |
| candidate view | `d2cb7f8`, E4.2 | graph candidate extract |
| Seliger discovery | `99b61b7` | seed topology |
| Seliger validation | `2b3aa9a` | no waterway skip-cliques |
| Water Router base | `b1e9036` stack | rules/contracts |
| API/live overlay | `03db21b` | FastAPI + click A/B |
| local LOS | `e005ac6` | sleeve shortcut |
| binary penalty | `99d855e` | later superseded |
| clearance | `10b27d0` | continuous cost |
| global LOS | `7067b5f` | full path pull |
| mesh overlay | `77cdaf3` | `?showMesh=1` |
| Steiner | `6a5bce5` | 400 m cap |
| vertex tangents | `bce29f1` | inner island vertices |
| stable Goal LoS | `80e9a27` | stable snapshot |
| strict shore attempt | `3b583ca`, PR #102 | topology chaos |
| rollback | `66c0b02` | tree restored to stable |

Номера PR, подтверждённые доступной историей Water Router: #92–#102. Отдельные PR могут быть закрыты/не слиты; номер не означает присутствие в текущей E4.2-ветке.

