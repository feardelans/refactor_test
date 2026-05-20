# Сервіс управління тренуванням (Python, In-Memory)

> **Перед здачею:** у бейджах нижче замініть `OWNER`, `REPO` та `SONAR_PROJECT_KEY` на свої значення з GitHub і SonarCloud.

[![CI](https://github.com/OWNER/REPO/actions/workflows/ci-pipeline.yml/badge.svg)](https://github.com/OWNER/REPO/actions/workflows/ci-pipeline.yml)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=SONAR_PROJECT_KEY&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=SONAR_PROJECT_KEY)
![Coverage](https://img.shields.io/badge/coverage-%3E70%25-green)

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
- `.github/workflows/ci-pipeline.yml` — CI: pytest + coverage + **upload-artifact** (ZIP з `coverage.xml`, `htmlcov/`, `reports/junit.xml`). Крок Sonar: після налаштування `SONAR_TOKEN` **рекомендовано прибрати `continue-on-error`**, щоб Quality Gate блокував злиття.

## Домен (коротко)

Актори: **спортсмен**, **тренер**. Сценарії: запис тренування, цілі, блокування, подія досягнення цілі. Патерни: **Strategy** (`WorkoutProgressStrategy`), **Observer** (`GoalEventPublisher`). Алгоритми штрафу за серію та пріоритет черги слота: `utils/penalties.py`, `utils/priority.py`.
