# Trust Factory · домашнє завдання Serhii Rozum

**Фабрика:** Trust Factory, власний фреймворк за принципами Lauren Tan (pstack): агенту довіряють через середовище (типи, лінти, ratchet, verification skill, окремий верифікатор), а з курсу додано межі довіри: перевірки з базової гілки, вердикт на конкретний SHA, ліміти й облік. Репозиторій `eresemai/trust-factory` (приватний), версія `acfbfde`.

**Проєкт:** сайт serhiirozum.com (G-SR Consulting; React 19, Vite, Tailwind, Vercel), репозиторій `eresemai/G-SR-Consulting` (приватний). Сценарій **DS-01**: форма `/contact` доступна за WCAG 2.2 AA на ширинах 360, 768 і 1280 px.

Репозиторії приватні, тому тут зібрано копії політики, логи, записи спроб, скриншоти й відео. Доступ до репозиторіїв для викладача надається за запитом.

## Головне

| Що | SHA | Результат | Доказ |
| --- | --- | --- | --- |
| Відомий дефект (main до виправлення) | `7d80414` | `DS-01: FAIL 0/3`, `tf-gate: FAIL check:design`, holdout 0/15 | [ds-01/evidence/run1-7d80414-gate.log](ds-01/evidence/run1-7d80414-gate.log) |
| Виправлення агента, спроба 1 з 2 | `1e38ca0` | `DS-01: PASS 3/3`, `tf-gate: PASS`, holdout 15/15 | [ds-01/evidence/run2-1e38ca0-gate.log](ds-01/evidence/run2-1e38ca0-gate.log) |
| Незалежний верифікатор | `1e38ca0` | `tf-verify: PASS`, 26/26 кроків сайту | [ds-01/verifier/tf-verify-comment.md](ds-01/verifier/tf-verify-comment.md) |
| Повтор на свіжому клоні: дефект повернуто відкатом | `c9b42cf` | `REJECTED … DS-01: FAIL 0/3` | [experiments/logs/02-defect-rejected-fix-accepted.txt](experiments/logs/02-defect-rejected-fix-accepted.txt) |
| Ті самі правила, виправлення повернуто | `3524f1b` | `ACCEPTED_BY_GATE … DS-01: PASS 3/3` | там само, [experiments/records/](experiments/records/) |
| Прихований дефект (підписи поміняно місцями) | `11f2610` | gate PASS, holdout 15/15, **верифікатор FAIL** | [experiments/verifier-swap/report.md](experiments/verifier-swap/report.md) |

## Матеріали

| Файл | Що в ньому |
| --- | --- |
| [docs/pfn-vs-lauren.md](docs/pfn-vs-lauren.md) | Порівняння Project Factory Next і підходу Lauren Tan: що сходиться, у чому розбіжності, що взяли з курсу, що від Lauren, що відкладаємо |
| [docs/experiments.md](docs/experiments.md) | 24 практичні перевірки з курсу: команда, очікування, результат, лог, таймкод у відео |
| [docs/cost-accounting.md](docs/cost-accounting.md) | Облік вартості: що збирається на кожну спробу і як порівняти фабрику з ручною роботою |
| [ds-01/](ds-01/README.md) | Сценарій DS-01: картка задачі, політика, логи, патч агента, вердикт верифікатора, негативні контрольні |
| [experiments/](experiments/) | Логи терміналу, записи спроб, журнал подій, звіт верифікатора про прихований дефект |
| [media/](media/) | Відео й скриншоти |

## Відео

- `media/trust-factory-ds01-demo.mp4` (2:08, «В1»): задача, правила, відмова на дефекті, запуск агента, приймання, верифікатор, негативні контрольні.
- `media/trust-factory-terminal-runs.mp4` (6:54, «В2»): запис терміналу. 0:00 перевірки входу · 0:54 дефект відхилено, виправлення прийнято · 1:51 захищений тест, змішаний diff, цикл імпортів · 2:59 прихований дефект · 3:36 вердикт верифікатора · 3:59 трасування SHA, ціна, секрети, дашборд · 5:04 пісочниця і нестабільність · 5:53 облік вартості.

## Як повторити

Потрібні доступ до `eresemai/G-SR-Consulting`, Node.js 22, Bun, Chromium (Playwright).

```bash
git clone https://github.com/eresemai/G-SR-Consulting.git site && cd site
# відмова на відомому дефекті і приймання виправлення за тими самими правилами
bash .trust-factory/run-task.sh prepare DS-01          # worktree ../site-DS-01-a1-*, гілка agent/DS-01-a1-*
cd ../site-DS-01-a1-*
git revert --no-edit -m 1 eb723c1                       # повертає дефект
bash ../site/.trust-factory/run-task.sh check DS-01 .   # REJECTED, DS-01: FAIL 0/3, exit 1
git revert --no-edit HEAD                               # повертає виправлення
bash ../site/.trust-factory/run-task.sh check DS-01 .   # ACCEPTED_BY_GATE, DS-01: PASS 3/3, exit 0
bash ../site/.trust-factory/run-task.sh trace DS-01     # LINKED
```

Записи спроб з'являються в `../tf-runs/DS-01/`. Інші команди наведено в [docs/experiments.md](docs/experiments.md) і логах.

## Межі

- Злиття, зміни політики й перевірок, деплой (Vercel Promote) робить людина. Самозлиття (рівень L2) вмикається лише після 59 перевірок поспіль без хибного PASS.
- Автор DS-01 працював без ізоляції ОС; пісочницю показано окремо. Верифікатор поки працює без пісочниці.
- Фактичну вартість моделі для DS-01 не виміряно (`null`). Збір вартості додано в PR 72 сайту.
- Вміст прихованого holdout не публікується, лише кількість пройдених кейсів.
- Код Project Factory Next і дашборда не копіювався, узято лише ідеї з посиланням на джерело.
