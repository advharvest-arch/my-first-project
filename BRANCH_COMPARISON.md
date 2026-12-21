# AquaRoute — сравнение веток и движков маршрутизации

Дата: 22 декабря 2026.  
Репозиторий: `advharvest-arch/my-first-project`.  
Правило: ничего не сливать и не чинить; это аналитический снимок.

Связанный документ: [`AQUAROUTE_HANDOVER.md`](AQUAROUTE_HANDOVER.md).  
Геоданные Селигера: [`handover/testdata/`](handover/testdata/).

Обозначения: **Факт** / **Исторический результат** / **Гипотеза** / **Неизвестно**.

---

# 0. Как устроен Git

**Факт.** Проект — не одна линейная «готовая» ветка.

- `main` = `14d405b` — ранняя production-карта. Не содержит E0–E4, WaterGraph, PostGIS, WRG, Water Router.
- Текущая база аудита `cursor/aquaroute-e42-routing-candidates-eb0a` = `d2cb7f8` — frontend + PostGIS до `water.routing_candidates`.
- Дальше идут **параллельные стеки** с общим предком ≥ `d2cb7f8`:
  - PostGIS graph E4.3–E9;
  - WRG physical mesh demo;
  - Seliger topology research;
  - Water Router CDT/A*/string-pull (PR #92–#102).
- Water Router **не влит** в E4.2. Архив и сравнение обязаны держать снимки раздельно.

Подтверждённые merged PR в `main`: #6, #8, #9.  
Water Router PR #92–#102 на момент аудита **open**, линейный stack, GitHub `mergeable_state: clean`. Номер PR ≠ присутствие в E4.2.

---

# 1. Сводная таблица семейств

| Семейство | Tip-ветка | SHA | Движок | Назначение | Готовность | Совместимость |
|---|---|---|---|---|---|---|
| Early production | `main` | `14d405b` | searoute-ts + ранний inland | карта мира, море, старт inland | устарело относительно стека | не содержит поздних слоёв |
| E4.2 current | `cursor/aquaroute-e42-routing-candidates-eb0a` | `d2cb7f8` | searoute + legacy Phase A/B/C + BRouter + shadow WaterGraph | актуальный frontend + PostGIS source store | **рабочий UI**; graph из БД нет | база для E4.3+, WRG, Seliger, WR |
| PostGIS graph | `cursor/aquaroute-e9-wg-integration-pilot-eb0a` | `5e84207` | WaterGraph из `routing_segments` + Dijkstra | offline graph PoC / hybrid flag | research/pilot | линейно поверх E4.2; sideline Belomor bind `1d40f18` |
| WRG demo | `cursor/wrg-demo-endpoint-bind-eb0a` | `9aad3ca` | CDT + A* + funnel на lake/reservoir overlay | клик A/B demo | demo, не production | параллельно E9; не Seliger Water Router |
| Seliger topology | `cursor/seliger-topology-visual-eb0a` | `e52ba71` | discovery/validation graph | OSM-связность Селигера | research docs + overlay | предок Water Router |
| Water Router stable | `cursor/water-router-open-los-eb0a` | `80e9a27` | OSM graph + CDT + A* + clearance + vertex pull | живой `?waterRouter=1` на fixture | **последняя стабильная геометрия** | не влит в E4.2 |
| Water Router revert | `cursor/water-router-shore-block-eb0a` | `66c0b02` | то же дерево, что `80e9a27` | git-запись отката PR #102 | дерево = stable | PR #102 открыт как revert |

---

# 2. Карточки веток

Ниже — не каждая промежуточная E-ветка в одну строку лога, а **tip семейства и ключевые алгоритмические шаги**. Промежуточные E0–E41, E2.x, E3.x линейно входят в своего потомка.

## 2.1. `main` — `14d405b`

- **Назначение.** Ранняя публичная карта.
- **Возможности.** Leaflet, searoute-ts, первые inland/open-water правки (#8, #9).
- **Плюсы.** Простой baseline.
- **Минусы.** Нет RouteTrace, WaterGraph, PostGIS, WRG, Water Router.
- **Нерешённые.** Весь последующий стек.
- **Тесты.** **Неизвестно** на этом SHA в текущем аудите.
- **Готовность.** Исторический production, не текущий.
- **Совместимость.** Merge всего стека в `main` — отдельный интеграционный проект.

## 2.2. E4.2 current — `d2cb7f8`

- **Назначение.** Актуальный frontend + изолированный PostGIS source store.
- **Возможности.**
  - море: `searoute-ts`;
  - inland: `measureWaterChain` Phase A mask / B BRouter / C candidates / Overpass;
  - safety validators, hydro gate (только high-confidence dam);
  - shadow WaterGraph (`USE_WATER_GRAPH=false`);
  - Hybrid `?wg=1`;
  - `water.objects` + members + staging + conflicts + `routing_relevance` + `routing_candidates`.
- **Плюсы.** Работающая карта; provenance OSM; candidate VIEW без proximity joins.
- **Минусы.** БД не питает runtime graph; `waterways.ts` монолит; BRouter/Overpass сеть; candidates включают lake ring ways (`RELATION_MEMBER` 116 544).
- **Нерешённые.** P4–P5 из handover: шлюзы, DB→router, VG-mid data gap.
- **Одинаковые маршруты (исторические, не пересчитаны в этом SHA):**

| Маршрут | A | B | Legacy факт |
|---|---|---|---|
| Belomor | 34.82,62.86 | 34.77,64.52 | OK ~365 ms |
| VG-mid (E2.2 вариант) | 44.52,48.7 | 46.1,47.2 | FAIL snap_empty ~16.6 s |
| VG-mid (другая таблица docs) | 45.9,47.75 | 46.95,47.0 | FAIL; **не путать варианты** |
| VG-D | 44.52,48.7 | 48.02,46.36 | OK ~0.3–0.7 s |
| N06 | 48.9,54.7 | 49.1,54.35 | OK BRouter, WG unbound, snap B 23.9 km |
| N08 | 49.05,55.75 | 48.45,55.82 | OK ~0.2–0.4 s |
| Seliger→Vokhma | 33.080173,57.438374 | 46.731219,59.404186 | bundled 2286.932 km |

- **Готовность.** Frontend usable; data layer usable as source store; routing graph **не готов**.
- **Совместимость.** Предок всех поздних стеков. Сама **не содержит** `water-data/research/`, WRG ingest, E4.3+ views.

Frontend verification в среде аудита (E4.2 tree + `npm ci`):

- Vitest: **3 failed / 393 passed / 396 total**, 2 files failed;
- timeouts: `e210-relation-aware-shadow` (5 s), `e213-mask-shadow` Belomor и VG-mid (60 s);
- **Гипотеза:** сетевой BRouter/Overpass, не регресс логики;
- `npm audit`: 7 уязвимостей (1 critical `vite`/`launch-editor`, 2 high `nanoid`/`source-map-js`, 4 moderate). **Не чинилось** по условию handover.

## 2.3. PostGIS graph E4.3–E9 — tip `5e84207`

Ветка: `cursor/aquaroute-e9-wg-integration-pilot-eb0a`.  
Sideline: `cursor/aquaroute-e9-belomor-terminal-bind-eb0a` = `1d40f18`.

| Шаг | SHA | Что добавлено |
|---|---|---|
| E4.3 | `397e034` | `routing_segments`, `geometry_class` VIEWs |
| E4.4 | `33165e7` | topology inference audit |
| E4.5 | `67e34a0` | topology rules PoC |
| E4.6 | `2e81b48` | exact-endpoint connected component |
| E5 | `e340970` | WaterGraph PoC из segments |
| E6 | `75b41d6` | safety validation |
| E7 | `75ab2a4` | Dijkstra Belomor pilot |
| E8 | `6a3ac5b` | NAVIGABLE / BLOCKED / UNKNOWN |
| E9 | `5e84207` | export + `USE_WATER_GRAPH` PostGIS pilot |

- **Плюсы.** Типизированные сегменты; safety layer; семантика NAVIGABLE; не proximity join.
- **Минусы.** Нет CDT/open-water; residual VB gap 8.76 km; lock portals не first-class; canonical relation geometry stale.
- **Belomor.** Graph ~217.031 km vs legacy 215.852 km (+0.55 %, E2.11 docs). Hybrid selected WaterGraph 37 ms e2e.
- **Готовность.** Isolated PoC / flag. Не default UI.
- **Совместимость.** Линейный rebase на E4.2 относительно прост. С WRG и Water Router — разные модели графа.

`water.gvr_water_objects` живёт на sideline `9113562`, **не** в текущей E4.2 schema.

## 2.4. WRG demo — `9aad3ca`

Цепочка `wrg-001` … `wrg-demo-endpoint-bind-eb0a`.

- **Назначение.** Physical overlay озёр/водохранилищ + CDT + A* + funnel, клик A/B, Test Build, Free Route.
- **Возможности.** Offline lake/reservoir mesh; funnel string-pull; endpoint bind к mesh edge (в т.ч. shoreline click + PIP jitter).
- **Плюсы.** Демонстрация areal routing без Seliger-only fixture; UI.
- **Минусы.** Не строгая OSM-identity topology Селигера; не vertex tangents; не clearance `f(d)=1+100/(d+1)`; не PostGIS candidate views как runtime.
- **Селигер fixture.** **Нет** в этом tip.
- **Готовность.** Demo. Production flag default off.
- **Совместимость.** Параллельный стек с E9; объединение с Water Router потребует выбора одной NavMesh-модели.

## 2.5. Seliger topology research — `e52ba71`

Цепочка: knyazha-seremo `e8d028f` → neighbor `5bdc996` → water-system-audit `6a93643` → discovery `99b61b7` → validation `2b3aa9a` → visual `e52ba71`. Затем `water-graph-build` `5552b78` (4 OSM topology rules).

- **Назначение.** Доказать связность водоёмов OSM-идентичностью.
- **Возможности.** Seed discovery, запрет waterway skip-cliques, debug GeoJSON, htmlpreview.
- **Плюсы.** Shared-node evidence; отрицательные кейсы Полонец/Хачин.
- **Минусы.** Это graph evidence, не судовой path.
- **Готовность.** Research complete как audit, не router.
- **Совместимость.** Прямой предок Water Router.

## 2.6. Water Router stack — PR #92–#102

Base: `osm-water-model-audit-eb0a`. Tip stable: `80e9a27`. Revert record: `66c0b02`.

| PR | Ветка | SHA | Алгоритм |
|---|---|---|---|
| #92 | `water-router` | `b1e9036` (+ `98c09f7`, `bca6d70`) | CDT + dual + A* + funnel; reported 16 042 Δ / 16 177 dual |
| #93 | `water-router-api-eb0a` | `03db21b` | FastAPI `POST /api/route`, `?waterRouter=1` |
| #94 | `water-router-los-eb0a` | `e005ac6` | local LoS в A* sleeves |
| #95 | `water-router-narrow-eb0a` | `99d855e` | binary island penalty ×2, 75 m |
| #96 | `water-router-clearance-eb0a` | `10b27d0` | continuous clearance; supersedes #95 |
| #97 | `water-router-global-los-eb0a` | `7067b5f` | global string-pull по reconstructed path |
| #98 | `water-router-show-mesh-eb0a` | `77cdaf3` | `?showMesh=1` |
| #99 | `water-router-steiner-eb0a` | `6a5bce5` | Steiner, `MAX_TRI_EDGE_M=400` |
| #100 | `water-router-tangent-eb0a` | `bce29f1` | island-ring tangents |
| #101 | `water-router-open-los-eb0a` | `80e9a27` | Goal LoS + `OPEN_SHORE_CLIP_M=250` **stable** |
| #102 | `water-router-shore-block-eb0a` | `3b583ca` затем `66c0b02` | strict outer-shore → chaos → revert |

Стабильные константы `80e9a27` (`route.py` / `build_navmesh.py`):

```text
MAX_TRI_EDGE_M = 400
_MAX_REFINE_PASSES = 24
CLEARANCE_K = 100
f(d) = 1 + 100/(d+1)
w = length * 0.5 * (f(da)+f(db))
OPEN_WATER_CLEARANCE_M = 75
OPEN_SHORE_CLIP_M = 250
island seed distance = 500 m
homotopy side threshold = 5 m
vertex_string_pull max iterations = 128
CRS: EPSG:4326 → EPSG:32636
```

- **Плюсы.** Строгая OSM topology; islands as holes; живой клик A/B; mesh overlay; unittest.
- **Минусы.** Только fixture Селигера; нет гарантии land-free на финальном Goal LoS; greedy tangents; не масштабируется; homotopy A* не hard constraint.
- **Автотесты на `80e9a27` в этой среде:** 94 cases, ran 89, 1 skipped, **SUCCESS**, 59.56 s, MAXRSS ~476 MB.
- **Готовность.** Research demo **стабилен визуально** с известным зигзагом у мыса. Не production Russia.
- **Совместимость.** Не влит в E4.2. Cherry-pick frontend overlay + Python package возможен, но данные/CRS/singleton API — отдельный runtime.

Broken experiment `3b583ca`: любая пересечина внешнего берега — obstacle, endpoint slop 20 m, outer shell vertices в `vertex_string_pull`. Результат: петли и самопересечения. Откат обязателен.

---

# 3. Где лучшая реализация каждого алгоритма

| Алгоритм | Лучшая ветка | SHA | Комментарий |
|---|---|---|---|
| Морская сеть | E4.2 / `main` lineage | `d2cb7f8` | `searoute-ts`; в WR отсутствует |
| Legacy inland Phase A/B/C | E4.2 | `d2cb7f8` | production path; `routePrefer()` в UI всегда `'river'` |
| BRouter provider + cache | E4.2 | `d2cb7f8` | 5 min success / 30 s negative |
| Open-lake grid A* | E4.2 | `d2cb7f8` | bundled masks |
| WaterGraph centerline + provenance | E2.4 в E4.2 и глубже E9 | `32d04a5` / `5e84207` | shadow в E4.2; PostGIS build в E9 |
| Hybrid WaterGraph-first | E2.15 | `dcdfa99` в E4.2 | `?wg=1` |
| Relation-aware Belomor shadow | E2.10 | `9073756` в E4.2 | |
| PostGIS source identity store | E4.2 | `d2cb7f8` | objects/members/conflicts |
| Routing candidate extract | E4.2 | `d2cb7f8` | VIEW; ring-way over-inclusion |
| Geometry class / segments | E4.3 | `397e034` | **нет в E4.2** |
| Topology rules / component PoC | E4.5 / E4.6 | `67e34a0` / `2e81b48` | нет в E4.2 |
| NAVIGABLE/BLOCKED/UNKNOWN | E8 | `6a3ac5b` | нет в E4.2 |
| Dijkstra on PostGIS graph | E7/E9 | `75ab2a4` / `5e84207` | нет в E4.2 |
| OSM seed topology discovery | Seliger visual / graph-build | `99b61b7` / `5552b78` | 4 evidence types |
| CDT NavMesh (Seliger holes) | Water Router | `bca6d70` → `80e9a27` | inner holes excluded by centroid cover |
| Steiner 400 m | WR #99 | `6a5bce5` | |
| Dual-graph A* | WR #92 | `98c09f7` | |
| Funnel на sleeve | WR #92 / WRG-005 | `98c09f7` / `f3e82f6` | WR — Seliger; WRG — lake overlay |
| Local polygon LoS | WR #94 | `e005ac6` | |
| Clearance cost | WR #96 | `10b27d0` | лучший cost; binary #95 устарел |
| Global vertex string pull | WR #100+#101 | `bce29f1` + `80e9a27` | inner rings only |
| Goal LoS с 250 m outer clip | WR #101 | `80e9a27` | **стабильный компромисс**, не safety proof |
| Mesh overlay `?showMesh=1` | WR #98 | `77cdaf3` | |
| Click A/B FastAPI | WR #93 | `03db21b` | |
| WRG funnel + endpoint bind | WRG-005 / demo bind | `f3e82f6` / `9aad3ca` | другой корпус |
| Strict outer-shore LoS | WR #102 | `3b583ca` | **наихудший**; не использовать |

Нет ветки, где одновременно: строгая OSM topology + CDT + PostGIS Russia graph + lock portals + production UI default.

---

# 4. Наработки только на отдельных ветках (нет в E4.2 `d2cb7f8`)

## 4.1. PostGIS E4.3–E9 (`5e84207`)

- SQL views `routing_segments`, `geometry_class`;
- Python PoC: topology inference/rules, E1 component, WaterGraph build, safety, Dijkstra, navigation semantics;
- `e9_export_postgis_wg_pilot.py`;
- docs `E4_3_*` … `E8_*`.

## 4.2. WRG (`9aad3ca`)

- `water-data/ingest/wrg_*.py`, tests, funnel/mesh/unified builders;
- demo UI Free Route / Test Build / public-boot CORS;
- endpoint bind к mesh.

## 4.3. Water Router (`80e9a27`)

- весь `water-data/research/`;
- `seliger_store.json.gz` и debug/golden GeoJSON;
- `.cursor/rules/osm-water-topology-routing.mdc`;
- `?waterRouter=1` overlay и proxy `/api` → `:8000`.

## 4.4. Sidelines

- GVR table `9113562`;
- area-bridge `adea656`;
- OSM inspect htmlpreview;
- Yandex Maps proto, Leaflet adapter — не AquaRoute routing.

---

# 5. Почему ветки разошлись и почему merge сложен

**Факт причин расхождения**

1. Сознательная изоляция экспериментов: «не ломать production».
2. Разные вопросы: «есть ли OSM-доказательство ребра?» vs «как провести лодку по открытой воде?» vs «как кликнуть A/B в демо?» vs «как хранить PBF identity?»
3. Разные графы: centerline nodes, triangle dual, lake overlay mesh, BRouter external graph.
4. Разные данные: Overpass live, bundled masks, PBF/PostGIS, frozen Seliger fixture.
5. Пользователь запрещал proximity joins, synthetic seams, silent land snap. Это блокировало «универсальный» stitch между стеками.

**Сложность объединения**

| Пара | Оценка |
|---|---|
| E4.2 → E4.3…E9 | Низкая/средняя: линейный stack, additive SQL/Python |
| E4.2 + Water Router overlay | Средняя: файлы почти не пересекаются; runtime два процесса + fixture vs DB |
| Water Router + WRG mesh | Высокая: две CDT реализации, разные constraints/tests |
| Water Router + PostGIS graph | Высокая: area NavMesh vs centerline segments; нужен portal contract |
| Всё в `main` | Очень высокая: `main` отстаёт на весь E0–E9 + три demo-стека |
| #102 в stable WR | Запрещено: ломает homotopy |

Конфликтов содержимого GitHub для WR PR stack на момент аудита не показано (`mergeable: clean`). Это **не** значит семантическую совместимость движков.

---

# 6. Четыре разных «геометрии», которые нельзя смешивать

| Слой | Что это | Где живёт | Можно ли по нему вести судно? |
|---|---|---|---|
| **Отображение карты** | Тайлы OSM/Esri/CARTO, Leaflet polyline, mesh overlay, debug GeoJSON | `basemap.ts`, `?showMesh=1`, preview HTML | Нет. Тайл не граф. |
| **Геометрия для маршрутизации** | То, по чему строится path: BRouter track, lake mask grid, CDT triangles, corridor centerlines, searoute network | `waterways.ts`, `open-lake.ts`, `build_navmesh.py`, `wrg_mesh.py` | Да, но слой выбирает движок. Маска озера ≠ OSM relation. |
| **Топология связности водоёмов** | Доказанные рёбра SHARED_NODE/WAY/ROLE/ENDPOINT | `build_water_graph.py`, PostGIS members, discovery JSON | Связность ≠ фарватер. Полоновка соединяет, но ширина/глубина не проверены. |
| **Фактическая судоходность** | Legal/physical passage: шлюзы, осадка, запреты, плотины | почти отсутствует; hydro-gate только high-confidence dam; E8 labels NAVIGABLE/UNKNOWN на PoC | **Не реализовано end-to-end.** BRouter success ≠ lock passage. |

Следствия:

- `name=*` и визуальный берег не доказывают ребро.
- `RELATION_MEMBER` ring way — геометрия берега, не centerline.
- `has_open_goal_los` 250 m — отображаемая линия может пересечь **отображаемый** берег, хотя inner islands блокируются.
- WaterGraph `DATA_GAP` честнее, чем «сшить» Волгу с Ахтубой по маске.

---

# 7. Минимальный тестовый набор Селигера

Скопирован без БД в [`handover/testdata/`](handover/testdata/). Источник `80e9a27`.

| Файл | Размер | Зачем |
|---|---|---|
| `seliger_store.json.gz` | 424 497 B | offline OsmStore, якорь r399081 |
| `seliger-water-router.geojson` | 82 155 B | 6 эталонных LineString + A/B |
| `seliger-knyazha-seremo.geojson` | 7 132 B | shared-node junction |
| `seliger-topology-validation.json` | 322 397 B | доказательства рёбер |
| `PROBLEM_ROUTES.md` | — | таблица координат и дефектов |

Полные debug dumps (1.4–2.5 MB) в testdata **не** копировались; они остаются в снимке `80e9a27` архива.

Store содержит острова (137 inner), пролив Полоновка, цепочку Княжа–Серемо, канал на Хачин, отрицательный Полонец.

---

# 8. Сохранённые координаты и геометрия путей

Полная геометрия: `handover/testdata/seliger-water-router.geojson`.

Кратко:

| ID | A (lon,lat) | B (lon,lat) | lengthM | pts | статус |
|---|---|---|---:|---:|---|
| south-to-north | 32.98807923, 57.13429050 | 33.06357503, 57.48431704 | 47805.6 | 109 | эталон Полоновки |
| around-khachin | 32.98511087, 57.09961967 | 33.00544870, 57.22625503 | 16495.0 | 30 | обход Хачина |
| knyazha-seremo | 32.99317973, 57.13333863 | 33.21847862, 57.29357252 | 32353.1 | 88 | OSM chain |
| to-knyazhka | 32.99317973, 57.13333863 | 33.24452793, 57.29191100 | 34155.5 | 97 | full chain |
| canal-beloe | 32.98807923, 57.13429050 | 33.00812737, 57.24544013 | 16112.0 | 42 | corridor |
| sigovka-sig | 32.98807923, 57.13429050 | 33.04944024, 57.06378933 | 37832.0 | 537 | река, много точек |

Визуальные дефекты острова 011 / Подолища: lon/lat **не сохранены** в Git. Не выдумывать.

Shared-node evidence (топология, не path):

- Селигер↔Княжа: `220277673`, `952396939`, `952397004`;
- Княжа↔Серемо: `220278932`, `749439906`, `952397092`;
- Селижаровка `r379295` ↔ Селигер: node `247941768`, way `28838371`.

---

# 9. Последняя фактически проверенная стабильная версия

| Вопрос | Ответ | Степень |
|---|---|---|
| Какой SHA считать **стабильным Water Router**? | `80e9a276b8420e25a143c02f762eeae8127c0ccd` | **Факт** (код + revert `66c0b02` к тому же дереву + unittest SUCCESS в этой среде) |
| Какой SHA считать **текущим frontend+PostGIS**? | `d2cb7f8` на `cursor/aquaroute-e42-routing-candidates-eb0a` | **Факт** дерево; vitest 3 timeout-fail |
| Проверялся ли глазами маршрут после revert #102? | Пользователь требовал «нормально, с одним зигзагом»; pixel-diff **не сохранён** | **Исторический результат** / визуально |
| Можно ли считать #102 (`3b583ca`) рабочей? | Нет | **Факт** |
| Есть ли одна ветка «всё вместе и стабильно»? | Нет | **Факт** |

Рекомендация продолжения:

1. Не сливать стеки.
2. Геометрию open-water развивать **от `80e9a27`**, не от `3b583ca`.
3. Данные России — от E4.2/`5e84207`, не подменяя OSM evidence маской.
4. Эталонные A/B Селигера — файлы в `handover/testdata/`.
5. Новый smoother — visibility graph + `water.covers(segment)`, отдельная ветка, corpus из GeoJSON выше.

---

# 10. Одинаковые маршруты на разных движках

Сравнение **не** является одним прогоном. Источники разные (docs E1.7/E2.2/E2.11/E2.15, golden GeoJSON, unittest).

| Маршрут | Legacy E4.2 | WaterGraph/Hybrid | PostGIS E7/E9 | Water Router `80e9a27` | WRG demo |
|---|---|---|---|---|---|
| Belomor 34.82,62.86→34.77,64.52 | OK ~365 ms, ~216 km | OK ~37 ms, 217.0 km | Dijkstra pilot OK | нет в fixture | нет Seliger/Belomor как WR |
| VG-mid | FAIL 16.6 s | FAIL ~81 s | нет склейки | n/a | n/a |
| N06 | OK BRouter ~3.2 s | fallback, B snap 23.9 km | disconnected | n/a | n/a |
| N08 | OK | WG 45.9 km / 215 ms | disconnected в E2.11 | n/a | n/a |
| Селигер south-north | не этот движок | нет | нет | 47.8 km golden OK | нет fixture |
| Селигер knyazha-seremo | нет | нет | нет | 32.4 km golden OK | нет |
| Хачин land | UI может snap (legacy) | n/a | n/a | `OUTSIDE_WATER` | bind-to-water (другая политика) |
| Полонец | неизвестно | n/a | n/a | `NO_PATH` | n/a |
| Селигер→Вохма | 2287 km historical | не WR | нет | нет (вне fixture) | нет |

---

# 11. Движки vs ветки (матрица)

| Движок | Код на E4.2 | Default on | Experimental branch | Устарел? |
|---|---|---|---|---|
| searoute-ts | да | море | — | нет |
| Legacy `waterways.ts` | да | inland | — | нет, но монолит |
| BRouter HTTP | да | Phase B | — | нет |
| Open-lake grid | да | Phase A | — | нет |
| WaterGraph TS shadow | да | off | E2.x / `?wg=1` | нет |
| PostGIS WaterGraph | нет | — | E5–E9 | нет, PoC |
| WRG Python mesh | нет | — | wrg-* | demo |
| Seliger UnifiedWaterRouter | нет | — | `80e9a27` | stable research |
| Binary island penalty | нет | — | #95 | **да**, заменён clearance |
| Strict Goal LoS #102 | нет | — | `3b583ca` | **да**, откатан |
| ruler/direct | да | UI measure | — | не навигация |

---

Конец сравнения. Не объединять ветки, пока нет общего контракта: OSM evidence → typed portal → local NavMesh → land-free geometric path.
