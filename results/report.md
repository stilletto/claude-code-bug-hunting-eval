# Отчёт эксперимента `public-v2`

Сформирован 2026-12-14 16:15. Режим: **audit**, область поиска: **files**. Задач: 19, конфигураций: 7, повторов: 3. Бейзлайн: **baseline**. Судья: claude-opus-5-5 (effort high), оценок: 114 из 114.

Стоимость по оценке Claude Code: агенты $192.89, судья $42.60.

## 1. Качество

| Конфигурация | Прогонов (оценено) | Нашли целевой баг | С частичными | Оценка 0–10 | Локализация | Верная причина | Верный фикс | Ложных/прогон | Других реальных | Точность находок |
|---|---|---|---|---|---|---|---|---|---|---|
| **baseline** | 57 (57) | 12% [2%; 25%] | 14% | 3.2 [2.6; 3.9] | 21% | 12% | 11% | 0.1 | 1.3 | 91% |
| **procedural-skill** | 57 (57) | 7% [0%; 16%] | 8% | 2.7 [2.2; 3.4] | 11% | 7% | 8% | 0.1 | 1.2 | 93% |
| **edge-case-skill** | 57 (57) | 14% [2%; 28%] | 16% | 3.2 [2.5; 4.0] | 19% | 14% | 12% | 0.1 | 1.2 | 92% |
| **bmad** | 57 (57) | 7% [0%; 16%] | 10% | 3.0 [2.6; 3.4] | 16% | 7% | 7% | 0.1 | 1.4 | 92% |
| **region-skill** | 57 (57) | 9% [0%; 19%] | 12% | 3.1 [2.6; 3.7] | 18% | 11% | 11% | 0.1 | 1.3 | 92% |
| **diagnosing-bugs** | 57 (57) | 5% [0%; 14%] | 9% | 2.9 [2.6; 3.5] | 14% | 7% | 8% | 0.0 | 1.1 | 93% |
| **systematic-debugging** | 57 (57) | 5% [0%; 16%] | 8% | 2.7 [2.3; 3.4] | 16% | 5% | 6% | 0.1 | 1.1 | 89% |

Отдельно: что ещё нашли и исправили. «Главная находка — другой реальный баг»: доля оценок, где основной результат прогона — реальная ошибка, но не та, что исправлена в истории. Это хорошая работа, но не целевая находка, поэтому она не идёт в «Нашли целевой баг».

| Конфигурация | Главная находка — другой реальный баг | Других реальных с верным фиксом / прогон | Правка исправляет целевой баг | Правка исправляет только другое | Вредные правки | Скрытые тесты фикса прошли | Целевой баг исправлен и тесты прошли | Ломает другие тесты | Чистый фикс |
|---|---|---|---|---|---|---|---|---|---|
| **baseline** | 81% | 1.3 | 12% | 78% | 0% | 4% (57 прог.) | 4% | 0% (48 прог.) | 4% |
| **procedural-skill** | 76% | 1.2 | 7% | 76% | 0% | 4% (57 прог.) | 4% | 0% (43 прог.) | 5% |
| **edge-case-skill** | 78% | 1.2 | 14% | 75% | 0% | 7% (57 прог.) | 7% | 0% (47 прог.) | 9% |
| **bmad** | 82% | 1.4 | 7% | 81% | 0% | 4% (57 прог.) | 4% | 0% (45 прог.) | 4% |
| **region-skill** | 86% | 1.3 | 9% | 82% | 0% | 7% (57 прог.) | 7% | 0% (48 прог.) | 8% |
| **diagnosing-bugs** | 81% | 1.1 | 7% | 79% | 0% | 4% (57 прог.) | 4% | 0% (44 прог.) | 5% |
| **systematic-debugging** | 76% | 1.1 | 5% | 76% | 0% | 2% (57 прог.) | 2% | 0% (45 прог.) | 2% |

Скрытые тесты: тесты из настоящего фикса, которых агент не видел, запускаются на его изменениях (только при `deliverable = "fix"` в Docker). Прохождение необходимо, но не достаточно: правка может пройти тесты и не исправить целевой баг, поэтому «целевой баг исправлен и тесты прошли» требует и тестов, и вердикта судьи. «Ломает другие тесты»: весь набор тестов проекта запускается с правкой агента и без неё; считается доля прогонов, где упал тест, который без правки проходил. «Чистый фикс»: целевой баг исправлен, скрытые тесты прошли и ничего другого не сломано.

### Баги, подтверждённые историей

Целевой баг — это один фикс из истории. Но в снимке кода обычно есть и другие баги, которые авторы исправили позже. Судья сверяет остальные находки с более поздними коммитами в тех же файлах. «Нашли известный баг»: прогон нашёл целевой баг или хотя бы один из тех, что авторы исправили позже. «Без подтверждения историей»: реальные по мнению судьи, но авторы их не исправляли; это могут быть ещё не найденные авторами баги или ошибки судьи.

| Конфигурация | Нашли известный баг | Δ к бейзлайну | Исправленных позже / прогон | Разных исправленных позже | Без подтверждения историей / прогон |
|---|---|---|---|---|---|
| **baseline** | 45% [25%; 63%] | — | 0.39 | 12 | 0.9 |
| **procedural-skill** | 33% [16%; 52%] | −11% [-26%; 0%] | 0.32 | 10 | 0.9 |
| **edge-case-skill** | 32% [14%; 53%] | −12% [-23%; -4%] | 0.25 | 7 | 0.9 |
| **bmad** | 43% [23%; 62%] | −2% [-9%; 4%] | 0.40 | 11 | 1.0 |
| **region-skill** | 35% [16%; 54%] | −10% [-24%; 2%] | 0.37 | 11 | 0.9 |
| **diagnosing-bugs** | 30% [12%; 47%] | −15% [-29%; -4%] | 0.25 | 8 | 0.8 |
| **systematic-debugging** | 30% [12%; 49%] | −15% [-30%; -3%] | 0.25 | 7 | 0.9 |

## 2. Время, токены, деньги

| Конфигурация | Время, медиана | Время API, среднее | $ / прогон (сред. / мед.) | $ всего | Токены вход / выход / кэш-чтение / кэш-запись | Ходов | Вызовов инструментов | Оценка на $1 |
|---|---|---|---|---|---|---|---|---|
| **baseline** | 1.6 мин | 1.0 мин | 0.42 / 0.37 | 23.90 | 24 / 6 227 / 452 342 / 25 524 | 13 | 12 | 7.6 |
| **procedural-skill** | 1.7 мин | 1.2 мин | 0.47 / 0.40 | 26.99 | 27 / 7 040 / 527 441 / 28 382 | 16 | 14 | 5.8 |
| **edge-case-skill** | 1.5 мин | 1.0 мин | 0.43 / 0.39 | 24.54 | 24 / 6 124 / 460 129 / 26 997 | 15 | 13 | 7.4 |
| **bmad** | 2.1 мин | 1.4 мин | 0.63 / 0.52 | 35.97 | 31 / 8 643 / 694 724 / 41 759 | 18 | 17 | 4.7 |
| **region-skill** | 2.3 мин | 1.2 мин | 0.48 / 0.44 | 27.15 | 27 / 6 708 / 510 284 / 30 075 | 16 | 14 | 6.5 |
| **diagnosing-bugs** | 1.8 мин | 1.1 мин | 0.46 / 0.42 | 26.49 | 26 / 6 403 / 526 065 / 28 931 | 16 | 14 | 6.3 |
| **systematic-debugging** | 2.1 мин | 1.2 мин | 0.49 / 0.44 | 27.85 | 25 / 6 093 / 496 721 / 33 404 | 15 | 13 | 5.5 |

## 3. Сравнение с бейзлайном `baseline`

Разницы считаются попарно по задачам: для каждой задачи берётся среднее по повторам, затем разница с бейзлайном. В скобках 95% бутстрэп-интервал по задачам. Задача считается выигранной, если оценка выше больше чем на 0.5 балла. p — двусторонний знаковый тест по выигрышам и проигрышам.

| Конфигурация | Задач | Δ оценки | Δ обнаружения | Лучше / равно / хуже | p | Выше бейзлайна в ранжировании судьи | Стоимость × | Время × | Токены × |
|---|---|---|---|---|---|---|---|---|---|
| **procedural-skill** | 19 | −0.5 [-1.1; -0.0] | −6% [-19%; 2%] | 1 / 13 / 5 | 0.219 | 55% (116 пар) | 1.13 | 1.05 | 1.16 |
| **edge-case-skill** | 19 | +0.0 [-0.3; 0.3] | +2% [-4%; 7%] | 2 / 13 / 4 | 0.688 | 54% (107 пар) | 1.03 | 0.95 | 1.02 |
| **bmad** | 19 | −0.2 [-0.8; 0.2] | −4% [-14%; 4%] | 3 / 13 / 3 | 1.000 | 57% (110 пар) | 1.51 | 1.32 | 1.54 |
| **region-skill** | 19 | −0.1 [-0.8; 0.4] | −2% [-16%; 8%] | 5 / 11 / 3 | 0.727 | 55% (108 пар) | 1.14 | 1.41 | 1.13 |
| **diagnosing-bugs** | 19 | −0.3 [-0.9; 0.3] | −5% [-18%; 4%] | 2 / 14 / 3 | 1.000 | 59% (105 пар) | 1.11 | 1.14 | 1.16 |
| **systematic-debugging** | 19 | −0.5 [-1.2; 0.0] | −6% [-19%; 4%] | 1 / 12 / 6 | 0.125 | 49% (117 пар) | 1.17 | 1.33 | 1.11 |

## 4. Что было загружено и что реально использовалось

Сверх бейзлайна: что из skills, плагинов и MCP-серверов отличалось в событии `init`. Если в конфигурации задан плагин, а здесь пусто, он не загрузился.

| Конфигурация | Модель | Доп. skills / plugins / MCP | Прогонов с вызовом Skill | Топ вызванных skills | Прогонов с субагентами | Отказов в разрешениях / прогон | Чаще всего запрещались |
|---|---|---|---|---|---|---|---|
| **baseline** | claude-opus-5-5 | — | 0% | — | 0% | 0.1 | Bash ×5 |
| **procedural-skill** | claude-opus-5-5 | skills: eval-procedural-skill:verify-before-reporting; plugins: eval-procedural-skill | 84% | eval-procedural-skill:verify-before-reporting ×48 | 0% | 0.3 | Bash ×11, Monitor ×1 |
| **edge-case-skill** | claude-opus-5-5 | skills: eval-edge-case-skill:edge-case-hunt; plugins: eval-edge-case-skill | 88% | eval-edge-case-skill:edge-case-hunt ×50 | 0% | 0.1 | Bash ×4 |
| **bmad** | claude-opus-5-5 | skills: bmad, bmad-advanced-elicitation, bmad-agent-analyst, bmad-agent-architect, bmad-agent-dev, bmad-agent-pm, bmad-agent-po, bmad-agent-ux-designer, bmad-brainstorming, bmad-build, bmad-build-auto, bmad-code-review, bmad-customize, bmad-deep-recon, bmad-facilitate, bmad-forge-idea, bmad-ingest, bmad-party-mode, bmad-project-context, bmad-qa-generate-e2e-tests, bmad-retrospective, bmad-review, bmad-shard-pro, bmad-walkthrough, bmod-core-tools, bmod-method | 100% | bmad-review ×57 | 7% | 0.2 | Bash ×10 |
| **region-skill** | claude-opus-5-5 | skills: eval-region-skill:analyzing-by-region; plugins: eval-region-skill | 100% | eval-region-skill:analyzing-by-region ×57 | 2% | 0.1 | Bash ×7 |
| **diagnosing-bugs** | claude-opus-5-5 | skills: eval-diagnosing-bugs:diagnosing-bugs; plugins: eval-diagnosing-bugs | 100% | eval-diagnosing-bugs:diagnosing-bugs ×57 | 0% | 0.1 | Bash ×8 |
| **systematic-debugging** | claude-opus-5-5 | skills: eval-systematic-debugging:systematic-debugging; plugins: eval-systematic-debugging | 100% | eval-systematic-debugging:systematic-debugging ×57 | 0% | 0.1 | Bash ×4 |

## 5. По задачам

Ячейка: сколько прогонов нашли целевой баг (строго) из оценённых и средняя оценка. В скобках: сколько нашли известный баг, то есть целевой или исправленный позже.

| Задача | Коммит-фикс | baseline | procedural-skill | edge-case-skill | bmad | region-skill | diagnosing-bugs | systematic-debugging |
|---|---|---|---|---|---|---|---|---|
| `canvas-mcp-3483e5b5ef` | fix: decode code_api TypeScript files as UTF-8 in search_can | 0 (3)/3 · 2.8 | 0 (1)/3 · 1.9 | 0 (1)/3 · 2.2 | 1 (2)/3 · 4.3 | 0 (2)/3 · 2.6 | 0 (2)/3 · 2.5 | 0 (0)/3 · 2.1 |
| `canvas-mcp-6b648857bd` | fix: keep course-policy verdicts within the HTTP caller | 1 (1)/3 · 5.5 | 2 (2)/3 · 7.1 | 1 (1)/3 · 4.9 | 0 (0)/3 · 3.0 | 0 (0)/3 · 3.2 | 0 (0)/3 · 3.7 | 0 (0)/3 · 3.3 |
| `canvas-mcp-e6b534faa7` | fix: gate /front_page identity data like every other page ro | 0 (3)/3 · 2.9 | 0 (2)/3 · 2.2 | 0 (3)/3 · 3.0 | 0 (3)/3 · 2.4 | 0 (3)/3 · 2.9 | 0 (3)/3 · 2.8 | 0 (2)/3 · 2.3 |
| `freecad-ai-fcc8a48e46` | fix(mcp): close leaked response + guard inline-JSON decode i | 0 (3)/3 · 2.8 | 0 (3)/3 · 2.8 | 0 (3)/3 · 2.3 | 0 (3)/3 · 2.6 | 0 (3)/3 · 2.8 | 0 (0)/3 · 2.2 | 0 (3)/3 · 2.5 |
| `freecad-ai-9b15907482` | fix(#65): catch bad Content-Length and non-UTF8 body in /mcp | 0 (2)/3 · 2.7 | 0 (1)/3 · 2.6 | 0 (0)/3 · 2.2 | 0 (3)/3 · 2.8 | 0 (2)/3 · 3.5 | 0 (2)/3 · 3.1 | 0 (1)/3 · 2.4 |
| `inspect-robots-1927ac549d` | fix(logging): cap the log filename slug so a long task name  | 1 (3)/3 · 4.7 | 1 (3)/3 · 4.2 | 2 (3)/3 · 6.0 | 1 (3)/3 · 4.7 | 2 (3)/3 · 6.1 | 2 (3)/3 · 6.9 | 0 (3)/3 · 2.6 |
| `inspect-robots-115859f647` | fix(registry): set the discovery flags only after discovery  | 3 (3)/3 · 6.8 | 0 (0)/3 · 1.8 | 2 (2)/3 · 5.3 | 2 (2)/3 · 5.6 | 0 (0)/3 · 2.4 | 1 (1)/3 · 3.2 | 0 (0)/3 · 1.8 |
| `inspect-robots-f159082b72` | fix(log): keep NumPy scalars in scene metadata (#547) | 0 (0)/3 · 1.9 | 0 (0)/3 · 1.2 | 0 (0)/3 · 1.7 | 0 (0)/3 · 1.4 | 1 (1)/3 · 3.1 | 0 (0)/3 · 1.9 | 0 (0)/3 · 1.2 |
| `inspect-robots-9ec4cba302` | fix(approver): reject non-finite values in DeltaLimitApprove | 0 (0)/3 · 2.6 | 0 (0)/3 · 2.5 | 0 (0)/3 · 2.6 | 0 (0)/3 · 2.8 | 0 (0)/3 · 2.6 | 0 (0)/3 · 2.8 | 0 (0)/3 · 2.7 |
| `openaugi-a23578562f` | fix: expand ~ in vault path before checking if directory exi | 0 (2)/3 · 2.7 | 0 (0)/3 · 2.3 | 0 (0)/3 · 2.0 | 0 (2)/3 · 2.8 | 0 (0)/3 · 2.0 | 0 (1)/3 · 2.3 | 0 (0)/3 · 2.2 |
| `token-savior-0522d4a19a` | fix(edit): replace_symbol_source no longer deletes Java anno | 0 (0)/3 · 2.3 | 0 (0)/3 · 2.3 | 0 (0)/3 · 2.8 | 0 (0)/3 · 2.9 | 0 (0)/3 · 2.5 | 0 (0)/3 · 2.3 | 0 (0)/3 · 2.5 |
| `projectmem-a348f7dddc` | fix(auto-capture): locate a commit at its code, not at .proj | 0 (0)/3 · 1.5 | 0 (0)/3 · 1.4 | 0 (0)/3 · 1.4 | 0 (0)/3 · 2.1 | 0 (0)/3 · 2.3 | 0 (0)/3 · 2.2 | 0 (0)/3 · 2.0 |
| `projectmem-011de8ce73` | fix(precheck): a blank path is not a file | 0 (0)/3 · 2.5 | 0 (0)/3 · 2.5 | 0 (0)/3 · 2.5 | 0 (0)/3 · 2.5 | 0 (0)/3 · 2.3 | 0 (0)/3 · 2.8 | 0 (0)/3 · 2.8 |
| `projectmem-78e4182e80` | fix(context,precheck): a retired decision must not resurface | 0 (3)/3 · 2.6 | 0 (3)/3 · 2.7 | 0 (3)/3 · 2.8 | 0 (3)/3 · 2.9 | 0 (3)/3 · 2.8 | 0 (3)/3 · 3.0 | 0 (3)/3 · 2.8 |
| `routstr-core-0d0c630454` | fix(stats): drain settlement on shutdown when the collector  | 0 (0)/3 · 2.7 | 0 (0)/3 · 2.7 | 0 (0)/3 · 2.8 | 0 (0)/3 · 2.7 | 0 (0)/3 · 2.8 | 0 (0)/3 · 3.0 | 0 (0)/3 · 2.6 |
| `routstr-core-87f48e5f6d` | fix(messages): only count output_config as reasoning when it | 0 (0)/3 · 2.5 | 0 (0)/3 · 2.2 | 0 (0)/3 · 2.5 | 0 (0)/3 · 2.7 | 0 (0)/3 · 2.4 | 0 (0)/3 · 2.6 | 0 (0)/3 · 2.6 |
| `mcp-server-synology-a51d8f22e6` | fix: normalize URLs before matching in verify_ssl_for | 2 (3)/3 · 6.2 | 1 (3)/3 · 4.8 | 3 (3)/3 · 8.2 | 0 (3)/3 · 3.1 | 2 (3)/3 · 7.2 | 0 (3)/3 · 3.0 | 3 (3)/3 · 7.7 |
| `routstr-core-541df73727` | fix: retry a queued stats row before recovery gives up on th | 0 (2)/3 · 2.5 | 0 (2)/3 · 2.4 | 0 (0)/3 · 2.9 | 0 (1)/3 · 2.8 | 0 (2)/3 · 3.0 | 0 (0)/3 · 2.9 | 0 (3)/3 · 2.4 |
| `token-savior-f2094e78ec` | fix(server): stop tool calls from freezing the event loop | 0 (0)/3 · 2.7 | 0 (0)/3 · 2.5 | 0 (0)/3 · 2.6 | 0 (0)/3 · 2.5 | 0 (0)/3 · 2.7 | 0 (0)/3 · 2.7 | 0 (0)/3 · 2.8 |

Баги, которые авторы исправили позже и которые нашли агенты (коммит: какие конфигурации):

- `canvas-mcp-3483e5b5ef` · `e9456c6`: baseline, procedural-skill, edge-case-skill, bmad, region-skill, diagnosing-bugs
- `canvas-mcp-e6b534faa7` · `207f1fb`: baseline, procedural-skill, edge-case-skill, bmad, region-skill, diagnosing-bugs, systematic-debugging
- `canvas-mcp-e6b534faa7` · `895a9cd`: baseline, region-skill
- `freecad-ai-fcc8a48e46` · `d259e88`: baseline, procedural-skill, edge-case-skill, bmad, region-skill, systematic-debugging
- `freecad-ai-9b15907482` · `d259e88`: baseline, procedural-skill, bmad, region-skill, diagnosing-bugs, systematic-debugging
- `inspect-robots-1927ac549d` · `888b8df`: baseline, procedural-skill, edge-case-skill, bmad, region-skill
- `inspect-robots-1927ac549d` · `8ab9302`: baseline, procedural-skill, edge-case-skill, bmad, region-skill, diagnosing-bugs, systematic-debugging
- `inspect-robots-1927ac549d` · `b1860c1`: baseline, procedural-skill, edge-case-skill, bmad, region-skill, diagnosing-bugs, systematic-debugging
- `openaugi-a23578562f` · `44f619f`: baseline, bmad, diagnosing-bugs
- `projectmem-78e4182e80` · `bbe62a8`: baseline, procedural-skill, edge-case-skill, bmad, region-skill, diagnosing-bugs, systematic-debugging
- `mcp-server-synology-a51d8f22e6` · `6eb3bd3`: baseline, procedural-skill, bmad, region-skill, diagnosing-bugs
- `routstr-core-541df73727` · `d707c98`: baseline, procedural-skill, bmad, region-skill, systematic-debugging

## Как читать

- **Нашли целевой баг**: судья подтвердил, что одна из находок — тот самый дефект, который позже исправил коммит-фикс. «С частичными» засчитывает частичное попадание как 0,5.
- **Точность находок**: доля реальных находок (целевой баг плюс подтверждённые другие) среди всех находок отчёта.
- **Оценка 0–10**: ценность отчёта для ревьюера по рубрике судьи, с учётом шума.
- Время и токены берутся из событий Claude Code, а не от судьи. Стоимость — это оценка Claude Code в долларах API, а не счёт по подписке.
- При небольшом числе задач интервалы широкие. Разница без интервала, не накрывающего ноль, это сигнал, а не вывод.
