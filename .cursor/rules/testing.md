# Стратегія тестування (pytest + coverage)

## Команди

```bash
pip install -e ".[dev]"
mkdir -p reports
pytest --cov=sport_training --cov-report=xml --cov-report=html --junitxml=reports/junit.xml
```

- **`coverage.xml`** — для SonarQube / SonarCloud (`sonar.python.coverage.reportPaths`).
- **`htmlcov/`** — HTML-звіт для ручного перегляду непокритих рядків.
- **`reports/junit.xml`** — JUnit XML для Sonar та CI (`sonar.junit.reportPaths`).

## Практики

- **Модульні**: ізольовані тести моделей, `clamp`, стратегій.
- **Інтеграційні**: `WorkoutLogService` з реальними `InMemory*` репозиторіями та тестовим listener.
- **Моки**: за потреби `unittest.mock.Mock(spec_set=Protocol)` для репозиторіїв, якщо треба симулювати помилки сховища (рідко для in-memory).

## Вимоги викладача

- Тримати **fail_under=70** у `pyproject.toml` (`[tool.coverage.report]`).
- Орієнтир **200+** тестів: додавайте `@pytest.mark.parametrize` на граничні значення, окремі файли під сценарії use case.
