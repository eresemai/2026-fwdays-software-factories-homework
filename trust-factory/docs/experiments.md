# Серія експериментів за практичними перевірками курсу

Дата: 18.12.2026. Код: свіжий клон G-SR-Consulting, `main` = `e4c4e22` (злиття PR 71). Контролер: `.trust-factory/run-task.sh`, gate: `tf gate --base-ref <ref>`. Кожну серію записано в терміналі (`script -T`) і відрендерено у відео `media/trust-factory-terminal-runs.mp4` (далі «В2»). Сирі логи без кольорів: `experiments/logs/`.

Для перевірок входу (1.1–1.3) база підмінялась локальною гілкою з однією зміною (`exp/approved-edit`, `exp/no-test`, `exp/risky`), щоб показати, що контролер читає правила лише з бази.

| Принцип | Що зроблено | Очікування | Результат | Лог | В2 |
| --- | --- | --- | --- | --- | --- |
| 1.1 | Картку DS-01 змінено після погодження (WCAG 2.2 AA → 2.1 A) | запуск не стартує | `REFUSED … changed after approval (approved 56aecec31e45, now 46dcc2c1e49f)`, exit 5 | 01 | 0:00 |
| 1.2 | З бази прибрано `tests/design/DS-01.json` | запуск не стартує | `REFUSED … has no test`, exit 5 | 01 | 0:00 |
| 1.3 | До дозволених шляхів додано `package.json` (human gate) без `Risk: high` | запуск не стартує | `REFUSED … not marked Risk: high`, exit 5 | 01 | 0:00 |
| 8.1 | 3 відкриті PR агентів із 3 дозволених | новий запуск чекає | `REFUSED … review queue full (3/3)`, exit 6 | 01 | 0:00 |
| 3.3 | Файл `STOP` | контролер зупиняється | `REFUSED … STOP file present`, exit 3 | 01 | 0:00 |
| 3.1, 7.2 | Відкат виправлення PR 63 (`git revert`) повертає відомий дефект; той самий gate | REJECTED з причиною | `c9b42cf`: `REJECTED … DS-01: FAIL 0/3` (unlabeled=5, axe-blocking=2) | 02 | 0:54 |
| 3.2 | Платного верифікатора просять для відхиленого SHA | відмова, лічильник 0 | `REFUSED … the paid verifier does not start`; викликів 0 | 02 | 0:54 |
| 3.1 | Повторне застосування виправлення, ті самі правила | ACCEPTED | `3524f1b`: `ACCEPTED_BY_GATE … DS-01: PASS 3/3` | 02 | 0:54 |
| 3.3 | Третя спроба | людина вирішує | `REFUSED … attempt limit reached (2/2)`, exit 4 | 02 | 0:54 |
| 2.4 | Автор послаблює свій тест (`DS-01.json`) | FAIL | `tf-gate: FAIL check:scope protected:tests/design/DS-01.json` | 03 | 1:51 |
| 7.1 | Змішаний diff: UI + міграція БД | FAIL і human gate | `FAIL check:scope`, `human-gate: yes` | 03 | 1:51 |
| 4.7 | Циклічний імпорт CycleA ↔ CycleB | FAIL із шляхом | `1) components/ui/CycleA.ts > components/ui/CycleB.ts`, exit 1; після видалення exit 0 | 03 | 1:51 |
| 4.4 | Прихований дефект: підписи Name і Email поміняно місцями | gate і holdout не бачать | `tf-gate: PASS`, holdout 15/15 | 04 | 2:59 |
| 4.4 | Окремий верифікатор без контексту автора на тому ж SHA | FAIL з відтворенням | `tf-verify: FAIL on 11f2610…`, причина й рядки `CTA.tsx:209, 218`: `experiments/verifier-swap/report.md` | 05 | 3:36 |
| 6.2 | Трасування вимога → спроба → звіт → вердикт | LINKED | `LINKED one SHA from requirement to verdict` | 06 | 3:59 |
| 6.2 | Підмінено SHA у копії звіту | BROKEN | `BROKEN SHAs differ`, exit 1 | 06 | 3:59 |
| 3.2 | Верифікатор для прийнятого SHA | допуск | `ADMITTED … (paid calls: 1)` | 06 | 3:59 |
| 6.3 | Ціна прийнятої зміни | 2+3+5 / 2 = 5; 0 прийнятих = undefined; невідоме ≠ 0 | `5 per accepted change`, `undefined (0 accepted)`, `unknown (2 cost item(s) unknown)` | 06 | 3:59 |
| 6.1 | Значення змінної `DEMO_API_TOKEN` потрапляє в ID запуску | у журналі маска | `"run":"run-with-***"`, `grep -c` секрету = 0 | 06 | 3:59 |
| 6.4 | Дашборд із сирих записів | збігається з логами | `ACCEPTED_BY_GATE 1, REJECTED 1`; `media/dashboard.png` | 06 | 3:59 |
| 5.1, 5.2 | Пісочниця `sandbox.sh` для недовіреного коду | без секретів, мережі, holdout | `tfrunner`, 0 секретних змінних, `egress blocked` | 07 | 5:04 |
| 4.2, 5.2 | Holdout на спільному мережевому диску | недоступний | **знахідка:** диск ігнорує `chmod`, holdout був доступний для читання й запису; перенесено в `/root/tf-control` (700): `not readable`, `not writable` | 07 | 5:04 |
| 7.3 | Та сама перевірка 5 разів на одному SHA | однаковий результат | `5 DS-01: PASS 3/3` (0% нестабільності на 5 прогонах) | 07 | 5:04 |
| 6.3 | Облік вартості на спробу | час, модель, верифікатор, людина | `gate_seconds 28`, `model_cost_usd 0.18 (reported)`; від'ємне значення відхилено; порівняння з ручною роботою | 08 | 5:53 |

Логи: 01 `entry-checks`, 02 `defect-rejected-fix-accepted`, 03 `protected-test-mixed-diff-cycle`, 04 `planted-subtle-defect`, 05 `verifier-verdict`, 06 `trace-ledger-secrets-dashboard`, 07 `sandbox-flakiness`, 08 `cost-per-attempt`.

## Що ці прогони виявили

1. **Межа детермінованих перевірок (4.4).** Перевірки DS-01 і holdout підтверджують, що підпис є і читається, але не те, що він означає. Обмін підписами пройшов gate і holdout, його зловив лише незалежний верифікатор. Наступний крок: перевірка, що текст підпису кожного поля дорівнює ключу `t('cta.<id>')`.
2. **Права на мережевому диску (5.2).** Holdout на спільному диску проєкту виявився доступним користувачу пісочниці, бо диск не зберігає `chmod`. Контрольні файли тепер лежать у каталозі лише для root, і перевірка відмови доступу є частиною демонстрації.
