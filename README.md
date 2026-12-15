# Помогают ли скиллы и фреймворки Claude Code находить баги?

**Интерактивный отчёт:** https://stilletto.github.io/claude-code-bug-hunting-eval/ (файл [index.html](index.html)).

> **English summary.** We ran Claude Code (Opus 5.5) on 19 real, historically fixed bugs from 8 small open-source Python repositories, comparing plain Claude Code with six add-ons: two in-house skills, the BMAD Method framework, and three public skills (analyzing-by-region, mattpocock's diagnosing-bugs, obra/superpowers' systematic-debugging). Each configuration ran 3 times per task in an isolated Docker container (399 runs), and a separate Claude judge graded the reports against the real fix and the repositories' later history. **No add-on beat plain Claude Code.** Most found known bugs less often (by 10–15 percentage points, significant for three of them); BMAD matched the baseline at 1.5× the cost.

## Коротко

Ни одна надстройка не находит баги лучше Claude Code без надстроек. Пять из шести находят известные баги **реже**, три из них значимо. BMAD держится на уровне чистого Claude Code, но стоит в 1.5 раза дороже.

| Конфигурация | Нашли целевой баг | Нашли известный баг* | Разница с baseline [95% ДИ] | $ / прогон | Скилл вызван |
|---|---|---|---|---|---|
| **Claude Code без надстроек** (baseline) | 12% | **45%** | — | 0.42 | — |
| BMAD Method 7.2.1 | 7% | 43% | −2 п.п. [−9; +4] | 0.63 | 100% |
| analyzing-by-region | 9% | 35% | −10 п.п. [−24; +2] | 0.48 | 100% |
| verify-before-reporting (свой) | 7% | 33% | −11 п.п. [−26; 0] | 0.47 | 84% |
| edge-case-hunt (свой) | 14% | 32% | **−12 п.п. [−23; −4]** | 0.43 | 88% |
| diagnosing-bugs (mattpocock/skills) | 5% | 30% | **−15 п.п. [−29; −4]** | 0.46 | 100% |
| systematic-debugging (obra/superpowers) | 5% | 30% | **−15 п.п. [−30; −3]** | 0.49 | 100% |

\* Известный баг — целевой баг задачи или другой баг в тех же файлах, который авторы проекта исправили позже (подтверждено коммитом). Жирным выделены разницы, у которых 95% доверительный интервал не накрывает ноль.

**Почему так.** Скиллы сужают поиск. edge-case-hunt ищет только граничные случаи. verify-before-reporting отбрасывает часть находок. Скиллы отладки (diagnosing-bugs, systematic-debugging) рассчитаны на известный симптом и тратят прогон на воспроизведение одного бага. Чистый Claude Code просматривает код шире и чаще натыкается на настоящие ошибки.

**Чего не было:** вредных правок 0%, ложных находок 0–0.1 на прогон, ни одна правка агента не сломала тесты проекта.

## Как тестировали

1. **Задачи из истории.** Мы искали коммиты-фиксы с тестами в небольших открытых Python-проектах, которые активно пишутся с помощью coding-агентов. Каждый фикс проверялся в Docker: тесты из фикса должны падать до него и проходить после. Затем модель-куратор отсеивала задачи, где фикс не баг, а изменение поведения. Воронка: 114 кандидатов → 19 задач из 8 репозиториев.
2. **Калибровка подсказки.** Для каждой задачи выбирался уровень подсказки: none, decoy, broad, category или area. Брался самый сильный уровень, при котором Claude Code без надстроек ещё промахивается. Так у надстроек было пространство показать себя.
3. **Прогон.** Агент (Claude Opus 5.5, Claude Code 2.1.335) получает снимок кода **до** фикса, без истории git. Задание: найти и исправить баги в файлах, которые менял фикс. Каждая пара «задача × конфигурация» прогоняется 3 раза, каждый раз в новом контейнере. Скиллы подключаются плагином, а строка в CLAUDE.md просит вызвать скилл при поиске дефектов.
4. **Оценка.**
   - Скрытые тесты из настоящего фикса запускаются на правке агента.
   - Весь набор тестов проекта запускается до правки и после неё.
   - Судья (Claude Opus 5.5, вслепую, без названий конфигураций) сравнивает отчёт агента с настоящим фиксом и с последующими коммитами в тех же файлах.
5. **Статистика.** Разница с baseline считается попарно по задачам: сначала берётся среднее по 3 повторам каждой задачи, затем разница. 95% интервал получен бутстрэпом по задачам.

Подробно: [method/README.md](method/README.md).

## Что в репозитории

| Путь | Что это |
|---|---|
| [index.html](index.html) | Интерактивный отчёт: схемы, графики, тепловая карта по задачам, раскрываемые подробности |
| [results/report.md](results/report.md) | Полный отчёт: качество, стоимость, время, вызовы скиллов, разбивка по задачам |
| [results/runs.csv](results/runs.csv) | Все 399 прогонов: оценки судьи, найденные баги, стоимость, токены, время |
| [results/summary.json](results/summary.json) | Сводка по конфигурациям в машинном виде |
| [results/tasks.jsonl](results/tasks.jsonl) | 19 задач: репозиторий, коммит-фикс, файлы, уровень подсказки, симптом |
| [method/](method/) | Конфигурация эксперимента, промпты агента, судьи и куратора, строки CLAUDE.md, наши два скилла |

## Оговорки

- **Набор небольшой.** 19 задач, 8 репозиториев, только Python. Эффект меньше примерно 10 п.п. на таком наборе не различить.
- **Отбор задач.** Задачи отбирались так, чтобы baseline промахивался. Это смещение в пользу надстроек, а не против них.
- **Судья — тоже модель.** Вердикты опираются на код и на реальные коммиты, но сопоставление находки с коммитом остаётся решением модели. Повторная оценка сдвигает цифры на 1–3 п.п.
- **Узкий сценарий.** Проверялся поиск неизвестных багов в указанных файлах. Скиллы отладки сделаны под другую задачу: отладку ошибки с известным симптомом. Её этот эвал не измеряет.
- **Цены.** Стоимость — оценка Claude Code в долларах API. Сравнение обошлось примерно в $235: агенты $193, судья $43.

## Источники надстроек

- BMAD Method 7.2.1: https://github.com/bmad-code-org/BMAD-METHOD
- analyzing-by-region @ b8e30a7: https://github.com/stilletto/analyzing-by-region
- diagnosing-bugs, mattpocock/skills @ 26fa27a: https://github.com/mattpocock/skills/tree/main/skills/engineering/diagnosing-bugs
- systematic-debugging, obra/superpowers @ 22f0b46: https://github.com/obra/superpowers/tree/main/skills/systematic-debugging
- verify-before-reporting и edge-case-hunt: [method/skills/](method/skills/)

Задачи взяты из открытых репозиториев их авторов: ссылки на репозитории и коммиты есть в [results/tasks.jsonl](results/tasks.jsonl).
