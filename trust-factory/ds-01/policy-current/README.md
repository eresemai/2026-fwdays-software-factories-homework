# Політика фабрики на сайті зараз (main `128d5c2`, після PR 71 і PR 72)

`../policy/` — копії на момент запуску DS-01 (`7d80414`). Тут — поточні версії, на яких зроблено серію експериментів 18.12.2026 ([../../docs/experiments.md](../../docs/experiments.md)). Збір вартості на спробу (PR 72) уже злито: `run-task.sh` записує `gate_seconds` і `cost`, `ledger.mjs` порівнює з ручною роботою.

| Файл | Призначення |
| --- | --- |
| `run-task.sh` | контролер: prepare (вхідні перевірки 1.1–1.3, 3.3, 8.1), check (gate + звіт на SHA), review (допуск платного верифікатора), trace (LINKED/BROKEN), cost (статті вартості спроби) |
| `env.json` | setup, checks, protected_paths, human_gate_paths, рівень довіри L1 і ліміти |
| `DS-01.md`, `.approved`, `.allowed` | вимога, її sha256 після погодження, дозволені файли |
| `run.sh`, `a11y.mjs`, `DS-01.json` | адаптер запуску: збірка, `vite preview`, Playwright + axe, звіт із SHA |
| `stop.sh`, `scope.sh`, `structure.sh` | STOP, межі прав агента, заборона циклічних імпортів |
| `sandbox.sh` | одноразова пісочниця: окремий користувач, без мережі й секретів |
| `ledger.mjs`, `dashboard.mjs` | ціна прийнятої зміни, read-only dashboard |
