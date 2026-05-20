# Сервіс управління тренуванням (Python, In-Memory)

<!-- Бейджі: Sonar — ключ `feardelans_refactor_test` (організація + ключ у SonarCloud). Якщо у тебе інший Project Key — заміни в URL лише параметр project= та id= -->

[![CI](https://github.com/feardelans/refactor_test/actions/workflows/ci-pipeline.yml/badge.svg?branch=main)](https://github.com/feardelans/refactor_test/actions/workflows/ci-pipeline.yml?query=branch%3Amain)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=feardelans_refactor_test&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=feardelans_refactor_test)
[![Coverage](https://img.shields.io/badge/coverage-%3E70%25-brightgreen)](https://github.com/feardelans/refactor_test)

Облік тренувань, цілей і планів без зовнішньої БД та зовнішніх API. Якість: **SonarQube / SonarCloud**, **pytest-cov** (мінімум **70%** для здачі; локально зазвичай **~90%+** рядків — частина гілок у `utils/formatting.py` залишена для подальших тестів).

**UML, діаграми та розгорнутий опис алгоритмів** — у окремому звіті; у репозиторії залишається технічна частина (код, тести, CI).

## Встановлення та тести

```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
mkdir -p reports
pytest --cov=sport_training --cov-report=xml --cov-report=html --junitxml=reports/junit.xml
```

Артефакти:

- `coverage.xml` — для SonarQube
- `htmlcov/index.html` — HTML покриття
- `reports/junit.xml` — результати тестів (JUnit)

## Структура

- `src/sport_training/` — `models`, `services`, `storage`, `utils`
- `tests/` — **330+** модульних та інтеграційних тестів (орієнтир **200+** виконано)
- `.cursor/rules/` — правила для ШІ-агентів
- `.github/workflows/ci-pipeline.yml` — CI: pytest + coverage + **upload-artifact**. Sonar запускається **лише якщо** в репозиторії є secret **`SONAR_TOKEN`** (SonarCloud → My Account → Security → Generate Token).

### SonarCloud (щоб бейдж Quality Gate був зелений)

1. [sonarcloud.io](https://sonarcloud.io) → імпортуй репозиторій **`feardelans/refactor_test`** (або створи проєкт з ключем **`feardelans_refactor_test`**).
2. GitHub → **Settings → Secrets and variables → Actions** → **New repository secret**: ім’я `SONAR_TOKEN`, значення — токен з SonarCloud.
3. Закоміть оновлений `sonar-project.properties` (ключ `feardelans_refactor_test`, організація `feardelans`) і перезапусти workflow.

## Домен (коротко)

Актори: **спортсмен**, **тренер**. Сценарії: запис тренування, цілі, блокування, подія досягнення цілі. Патерни: **Strategy** (`WorkoutProgressStrategy`), **Observer** (`GoalEventPublisher`). Алгоритми штрафу за серію та пріоритет черги слота: `utils/penalties.py`, `utils/priority.py`.
