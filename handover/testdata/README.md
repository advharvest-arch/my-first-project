# Минимальный воспроизводимый набор геоданных Селигера

Источник: Git ref `80e9a276b8420e25a143c02f762eeae8127c0ccd`
(`origin/cursor/water-router-open-los-eb0a`). Копии сделаны `git show`,
без изменения рабочей PostGIS и без пересчёта маршрутов.

В текущей E4.2-ветке (`d2cb7f8`) этих файлов нет. Они живут только
в стеке Water Router / Seliger research.

## Состав

| Файл | Назначение |
|---|---|
| `seliger_store.json.gz` | Offline `OsmStore`: 26 845 nodes, 1 683 ways, 63 relations. Якорь `relation/399081`. |
| `seliger-water-router.geojson` | 6 эталонных маршрутов `UnifiedWaterRouter` + точки A/B. |
| `seliger-knyazha-seremo.geojson` | Минимальный junction: shared nodes Селигер↔Княжа↔Серемо. |
| `seliger-topology-validation.json` | Доказательства рёбер DIRECT_OSM / WATERWAY_CONNECTOR. |
| `PROBLEM_ROUTES.md` | Координаты, длины, статусы и известные визуальные дефекты. |

## Что покрывает store

- Селигер `r399081`: 2 outer, 137 inner (острова, включая Хачин `w30171650`).
- Пролив Полоновка `r1203668`.
- Цепочка Княжа `w81753515` → Серемо `r9617478` → … → Княжка `r18072605`.
- Канал `w167688573` и Белое-южное `w20542134`.
- Отрицательные кейсы: Полонец `r1236637` (рядом, не в компоненте), островные пруды.

## Как прогнать без БД

Нужен снимок Water Router `80e9a27` (см. `BRANCH_COMPARISON.md` и
`AQUAROUTE_HANDOVER.md` §14.5):

```bash
git worktree add ../aquaroute-water-router 80e9a27
cd ../aquaroute-water-router/water-data/research
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=. python3 -m unittest tests.test_route tests.test_seliger_regression -v
```

Тесты читают fixture из
`water-data/research/tests/fixtures/seliger_store.json.gz`.
Этот каталог содержит ту же копию для передачи.
