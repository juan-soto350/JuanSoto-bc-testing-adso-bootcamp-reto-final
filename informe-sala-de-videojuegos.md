# Informe Cazamutantes — Sala de videojuegos / Arcade

- Slug: `sala-de-videojuegos` · Entidad: `maquina` (`nombre`, `ubicacion`, `tarifa` ≤ 50000) · Backend: express
- Inicio: 2026-12-02 19:11 · Informe: 2026-12-02 21:24
- XP: 1050 · Nivel: Leyenda QA
- Jefe final: 6 min 19 s

| # | Misión | Semana | Mutantes eliminados | Superada | Pistas |
|---|---|---|---|---|---|
| 1 | Primer E2E | S1 | 2/2 | 2026-12-02 20:02 | 0 |
| 2 | Unitarias y cobertura | S2 | 2/2 | 2026-12-02 20:11 | 0 |
| 3 | Componentes | S3 | 2/2 | 2026-12-02 20:24 | 0 |
| 4 | Contrato del API | S4 | 2/2 | 2026-12-02 19:40 | 0 |
| 5 | Dobles de prueba | S5 | 2/2 | 2026-12-02 19:40 | 0 |
| 6 | Integración con BD | S6 | 2/2 | 2026-12-02 19:40 | 0 |
| 7 | Playwright a fondo | S7 | 2/2 | 2026-12-02 20:24 | 0 |
| 8 | CI completo | S8 | — | 2026-12-02 20:30 | 0 |
| 9 | Mutante fantasma | S1-S8 | — | 2026-12-02 21:06 | 0 |

## Insignias

- 🎬 Primer contacto
- 🔬 Microscopio
- 🧩 Ensamblador
- 📜 Notario del contrato
- 🎭 Maestro de dobles
- 🗄️ Guardián de datos
- 🕹️ Titiritero
- 🏭 Fábrica verde
- 👻 Cazafantasmas
- 🎯 Francotirador (3 misiones sin pistas)
- ⚡ Relámpago (jefe en menos de 20 min)

## Huellas de la suite

Huella de cada archivo de test y del workflow, sin espacios ni saltos de línea.

- huella `745d7f3e04ae0ff2` .github/workflows/ci.yml (84 líneas)
- huella `ecf40f631d6533e6` api/tests/api.test.js (126 líneas)
- huella `e245634c76b48804` api/tests/notifier.test.js (119 líneas)
- huella `37290cefe0264167` api/tests/repository.test.js (110 líneas)
- huella `05adee71f435946c` api/tests/service.test.js (162 líneas)
- huella `c56bd3497dc4c001` e2e/tests/maquinas.spec.js (25 líneas)
- huella `a156926e89a8dd11` e2e/tests/red-y-errores.spec.js (122 líneas)
- huella `bacf9374c356f85b` front/tests/App.test.jsx (78 líneas)
- huella `3cd45347d8545148` front/tests/MaquinaForm.test.jsx (74 líneas)

Sello: b1030b71a0e28958a96f24a1d0a89851
