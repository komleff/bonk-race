# Progress

Отслеживание статуса задач.

## Контроль изменений

- **last_checked_commit**: PR #25 `fix/bonklab-render-interpolation` @ 13 марта 2026
- **Активная ветка**: `fix/bonklab-render-interpolation` (PR #25 ready to merge)
- **Production:** BonkLab на GitHub Pages, основная игра не задеплоена
- **Версия:** 0.5.0 → 0.6.0
- **GDD версия**: v4.0 (`docs/gdd/GDD-index.md`)

---

## Sprint: BonkLab Render Interpolation (13 марта 2026) — ЗАВЕРШЁН

**PR:** #25 (`fix/bonklab-render-interpolation`) — APPROVED, ready to merge
**Ревью:** Copilot (×2), GPT-5 Codex, GPT-5.3-Codex, Claude Opus 4.6 (×2)
**Тесты:** 15/15

- [x] Объединение двух RAF-циклов в один (main.ts)
- [x] Интерполяция состояния между тиками физики (getInterpolatedState)
- [x] syncPrevState() во всех точках телепортации
- [x] lerpAngle() для углов через ±π
- [x] Однопроходный drawTrail() O(N) вместо O(10N)
- [x] Number.isFinite guard в update()
- [x] Пересчёт distanceM/progressPct по интерполированной позиции
- [x] Русификация комментариев (убраны англицизмы)
- [x] Версия в тулбаре BonkLab

---

## Sprint: BonkLab Tech Debt + Zone Tuning + Arena Balancing (13 марта 2026) — ЗАВЕРШЁН

**PR:** #22 (`fix/bonklab-techdebt`) — Merged
**Ревью:** Copilot, Claude Opus (2x), GPT-5 Codex — замечания исправлены
**Тесты:** 15/15

- [x] bonk-race-hyf: correctionPercent в static collisions
- [x] bonk-race-ovb: Zone modifier 1-tick lag
- [x] bonk-race-dom: lastDensity dual ownership
- [x] bonk-race-yno: tickOrbs OrbTickConfig
- [x] bonk-race-d63: Spike knockback → spikeResolver.ts
- [x] bonk-race-pdi: «Плотность» → «Насыщенность»
- [x] Тюнинг зон: Ice, Turbo, Mud, Sand
- [x] Балансировка арены: зоны 8, камни 4, шипы 2, проходы 1

---

## Sprint: Trail Coloring + Spike Knockback (11 марта 2026) — ЗАВЕРШЁН

**PR:** #17 (`feat/trail-coloring`) — Merged
**Ревью:** 6/6 APPROVED
**Тесты:** 15/15

- [x] bonk-race-ayk: Динамическая окраска следов (3 паттерна)
- [x] bonk-race-zig: Spike knockback + destroy опции

---

## Sprint: Trails + Direction Triangle (11 марта 2026) — ЗАВЕРШЁН

**PR:** #15 — Merged | **Тесты:** 21/21

---

## Sprint: Анизотропное трение v0.3.0 (10 марта 2026) — ЗАВЕРШЁН

**PR:** #14 — Merged | **Ревью:** 5× APPROVED | **Тесты:** 15/15
- [x] bonk-race-b18: Анизотропное трение (epic — закрыт)

---

## Countdown и респаун-оверлей (10 марта 2026) — В РАБОТЕ

**PR:** #12 — Open
- [x] bonk-race-a5b: Countdown 3→2→1→Go! (закрыт)
- [x] bonk-race-4iq: Go!-Go! после смерти (закрыт)
- [ ] GhostRecorder: запись кадров во время freeze/respawnGo
- [ ] Русификация комментариев

---

## Ожидает следующий спринт

### Техдолг

| Приоритет | Beads ID | Проблема |
|-----------|----------|---------|
| P1 | bonk-race-b18.1 | raceMain.ts — анизотропное трение (LG-6) |
| P1 | bonk-race-6nu | Серверная интеграция movementSystems (LG-5) |
| P2 | bonk-race-sz1 | reverseZoneAngleDeg — не реализован |
| P2 | bonk-race-qp0 | BonkLab track editor |
| P2 | — | Пресеты зон в balance.json |
| P2 | — | Weighted random для зон |
| P2 | bonk-race-lx2 | runs/submit идемпотентность |
| P2 | — | tick() аллокации: pre-allocation, trail aging |
| P3 | bonk-race-t7p | Sub-pixel anti-aliasing blur |
| P3 | bonk-race-col | Guest opponent ghost profiles |

### Приоритетные фичи

1. BonkLab track editor — визуальное редактирование
2. DevAuth flow — переключение профилей
3. CI/CD — GitHub Actions

---

*История slime-arena: `.memory_bank/archive/`*
