# Фінальний звіт про стан проєкту

**Проєкт:** «Після титрів» — вебплатформа рецензій і рекомендацій фільмів і серіалів  
**Команда:** Ctrl-Alt-Defeat · **Стан на:** 07.12.2026 · **Версія:** [v1.2.0](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/releases/tag/v1.2.0)  
**Сайт:** <https://pislya-tytriv.onrender.com>

Як запустити проєкт і де що лежить, описано в [README](../README.md). Тут ми підсумовуємо, що обіцяли, що зробили і чим це підтверджено.

## 1. Що зроблено

Обіцянки команди зафіксовані в [user-stories.md](../docs/requirements/user-stories.md) і [requirements.md](../docs/requirements/requirements.md). Наприкінці курсу до них додалися ранги, досягнення й голоси за рецензії (US-014, US-015, FR-013, FR-014). Зараз реалізовано всі 15 історій і 14 функціональних вимог; кожна пов'язана з тестами в [RTM](../docs/requirements/rtm.md), а скрипт `scripts/verify_traceability.py` у CI перевіряє, що тести справді існують.

| Що вміє система | Вимоги | Історії |
|---|---|---|
| Реєстрація з підтвердженням email, вхід, відновлення пароля, захист акаунтів | FR-001 | US-011 |
| Каталог з TMDB (фільми, серіали, мультфільми), пошук, фільтри за жанром і роком, сортування | FR-002, FR-010, FR-012 | US-003, US-005, US-009, US-012 |
| Оцінка 1–10 і рецензія лише для переглянутого, списки «Переглянути пізніше» й «Переглянуте» | FR-003–FR-006 | US-001, US-002, US-004 |
| Сторінка тайтлу: рейтинг глядачів, рецензії, трейлер, актори, сезони, частини серії, схожі | FR-012 | US-008, US-013 |
| Рекомендації за жанрами вподобаного, з окремим сценарієм для нового користувача | FR-007 | US-007 |
| Модерація: видалення рецензій автором або адміністратором, тимчасове й постійне блокування | FR-008, FR-009 | US-006 |
| Багаторівневі коментарі, голоси за рецензії, ранги й досягнення в профілі | FR-011, FR-013, FR-014 | US-010, US-014, US-015 |

Інтерфейс доступний українською та англійською, зі світлою й темною темою.

**Що не встигли або зробили інакше, ніж планували:**

- **Навантажувальні тести k6** (T-008, T-015, T-022; `tests/perf/`) написані, але запускаються вручну: у CI їх немає, тож перевірка PERF-001 не автоматизована.
- **Доступність REL-001 (99 %)** окремим монітором не вимірюється. Є workflow keep-alive кожні 10 хвилин і записи розгортань; зовнішній сервіс моніторингу ми не підключали.
- **Кеш Redis** з архітектури Lab 3 не знадобився: PERF-001 виконується прямими запитами до PostgreSQL з індексами. Рішення описано в [ADR-003](../docs/architecture/decisions/ADR-003.md) і [HLD](../docs/architecture/high-level-design.md).
- **Окремої таблиці рекомендацій і скарг** не робили. Рекомендації обчислюються під час запиту, скарги замінила модерація адміністратором ([модель даних](../docs/architecture/data-model.md)).

## 2. Як запустити і перевірити

- **Онлайн:** <https://pislya-tytriv.onrender.com>. Сервіс безкоштовний; якщо він «спав», перше відкриття триває до хвилини.
- **Демо-акаунт користувача** показується у вікні входу з кнопкою «Підставити». Можна також зареєструватися на власну пошту: лист підтвердження приходить з Gmail команди.
- **Акаунт адміністратора** (`admin@gmail.com`) дає сторінку «Користувачі», блокування й видалення рецензій. Пароль у коді не зберігається і передається викладачу окремо ([README, розділ 6](../README.md#6-демо-акаунти)).
- **Локально:** `docker compose up --build` (сайт і PostgreSQL на <http://localhost:8000>) або окремо бекенд і фронтенд — покроково в [README, розділи 2–5](../README.md#інструкція-із-запуску-системи). Без ключа TMDB каталог заповнюється вбудованим набором із 30 тайтлів.
- **Документація API:** Swagger на `/api-docs` і [OpenAPI-специфікація](../docs/api/openapi-generated.yaml).

## 3. Докази якості

| Що | Результат | Де подивитися |
|---|---|---|
| Останній зелений CI на `main` | CI Test #988 (07.12.2026): 562 швидкі + 19 повільних тестів на PostgreSQL 16, 64 тести надійності, 254 тести фронтенду, gitleaks, збірка Docker | [run 47863133273](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/actions/runs/47863133273) |
| Покриття бекенду | **97.64 %** при порозі 80 % (MAINT-001), CI падає нижче порогу | job `build` у прогоні вище; [стратегія тестування](../docs/testing/testing-strategy.md) |
| SonarQube Cloud до/після рефакторингу | Code Smells 4 → **0**, Technical Debt 20 хв → **0**, Duplicated Lines 0.5 % → **0 %**; Security, Reliability, Maintainability — **A**; Quality Gate пройдено | [sonarcloud-report.md](../docs/refactoring/sonarcloud-report.md) |
| Статичний аналіз і секрети | black, ruff, bandit, eslint, gitleaks у pre-commit і CI | [static-analysis.md](../docs/code-quality/static-analysis.md) |
| Реліз за SemVer | v1.0.0 → v1.1.0 → **v1.2.0** (24.11.2026); тег і GitHub Release створює `release.yml`, версія збігається в `pyproject.toml`, `package.json` і CHANGELOG | [CHANGELOG.md](../CHANGELOG.md), [Releases](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/releases) |
| Надійність | 17 ризиків знайдено й виправлено, тести надійності — обов'язкова перевірка PR | [reliability-report.md](../docs/reliability/reliability-report.md) |
| Безпека | Модель загроз STRIDE: 5 меж довіри, 59 загроз з контрзаходами | [threat-model.md](../docs/architecture/threat-model.md) |
| DORA | 54 розгортання на тиждень, медіана часу до змін 22.5 хв, 0 % збоїв змін на `main` (01–13.11) | [dora-auto.md](../docs/ci-cd/dora-auto.md), [dora-summary.md](../docs/ci-cd/dora-summary.md) |

## 4. Відомі обмеження

- **Холодний старт.** Render і Neon на безкоштовних планах засинають; keep-alive це пом'якшує, але першу відповідь після паузи доводиться чекати.
- **Ліміти запитів у пам'яті процесу.** Обмеження входу, реєстрацій, листів і коментарів коректні, доки сервер працює одним екземпляром; після перезапуску лічильники обнуляються.
- **Пошта.** Листи йдуть через Google Apps Script з однієї скриньки Gmail з денною квотою.
- **Дані TMDB.** Без українського перекладу показується англійська назва; трапляються помилки в самих даних TMDB (наприклад, підзаголовок, повторений двічі).
- **Мобільна версія.** Категорії, пошук і сортування працюють, але меню жанрів і років відкривається лише на ширших екранах.
- **Безпека.** Відомих невиправлених вразливостей немає: після рефакторингу SonarQube Cloud показував 0 open issues, а нові зауваження ми виправляємо до злиття PR; gitleaks і bandit чисті. Залежності оновлює Dependabot, але окремого аудиту вразливостей (pip-audit, npm audit) у CI немає. База працює однією роллю-власником (обмеження безкоштовного Neon).
- **Таблиця `ratings`** лишилася в схемі, але оцінка зберігається разом з рецензією.

**Що зробили б далі:** запуск k6 за розкладом і зовнішній моніторинг доступності; Redis для лімітів і кешу, щоб працювати кількома екземплярами; pip-audit і npm audit у CI; фільтри жанрів на мобільному; міграція на Tailwind CSS 4; власний поштовий домен.

## 5. Хто що зробив

- **Михайло Крилов** — фронтенд на React ([#99](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/99), [#120](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/120), [#122](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/122)); рекомендації, сортування, коментарі, «Переглянути пізніше», блокування ([#128](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/128), [#127](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/127), [#137](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/137), [#139](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/139), [#183](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/183)). Також сторінка фільму з TMDB ([#240](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/240)), ранги, досягнення й голоси ([#195](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/195), [#197](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/197), [#198](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/198)). На ньому розгортання на Render + Neon і пошта ([#173](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/173), [#186](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/186)), UML ([#24](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/24)), автоматичні метрики DORA і релізи ([#257](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/257), [#281](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/281)).
- **Іван Ліфєнцєв** — реєстрація й JWT ([#138](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/138)), база каталогу й синхронізація з TMDB ([#125](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/125)), «Переглянуте» ([#140](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/140)), видалення рецензій із захистом від чужого доступу ([#142](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/142)). Також надійність API ([#205](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/205), [#222](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/222)), фіксація залежностей із хешами ([#181](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/181)), звіт SonarCloud ([#116](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/116)), метрики DORA і публікація образу в GHCR ([#235](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/235), [#267](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/267)).
- **Юлія Галка** — історії користувачів, модель даних і дизайн API ([#7](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/7), [#25](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/25), [#44](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/44)), рецензії в PostgreSQL ([#70](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/70)), стратегія тестування ([#90](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/90)). Також рефакторинг AuthModal і MovieCard ([#179](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/179)), надійність бази ([#218](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/218)), швидкий і повільний набори тестів та пошук нестабільних тестів ([#265](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/265)).
- **Максим Годік** — статут команди, історії US-009 і US-010 у RTM ([#9](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/9), [#16](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/16), [#17](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/17)), матриця атрибутів якості ([#45](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/45)), виправлення Bandit B104 ([#76](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/76)); брав участь до Лаби 5.
- **Владислав Виговський** — документ вимог і перша версія RTM ([#6](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/6), [#19](https://github.com/ukma-fin-ssdm-2026/ctrl-alt-defeat/pull/19)); брав участь у Лабах 1–2.
