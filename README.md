# Документація онлайн-платформи для навчання

Ласкаво просимо до офіційної документації проекту. Цей репозиторій реалізує підхід **Documentation as Code (DaC)** — уся документація зберігається поряд із кодом, версіонується через Git і генерується у статичний сайт.

## Структура документації

| Розділ | Файл | Опис |
|--------|------|------|
| Специфікація системи | [architecture/SSD.md](architecture/SSD.md) | Функціональні та нефункціональні вимоги |
| Архітектура ПЗ | [architecture/SDD.md](architecture/SDD.md) | Компоненти системи, API, взаємодія |
| Інфраструктура | [architecture/ISD.md](architecture/ISD.md) | Середовище розгортання, масштабування |
| Стратегія тестування | [quality/test-strategy.md](quality/test-strategy.md) | Рівні тестування, інструменти |
| Матриця простежуваності | [quality/traceability-matrix.md](quality/traceability-matrix.md) | Зв'язок вимог і тест-кейсів |
| Онбординг розробника | [developer/onboarding.md](developer/onboarding.md) | Налаштування середовища розробки |
| Документація (ЛР-9) | [docs/api-contract.md](docs/api-contract.md) | Контракт API |
| Документація (ЛР-9) | [docs/storybook-ui.md](docs/storybook-ui.md) | UI Документація (Storybook) |
| Документація (ЛР-9) | [docs/ci-cd-docs.md](docs/ci-cd-docs.md) | Процес CI/CD |
| Документація (ЛР-9) | [docs/definition-of-done.md](docs/definition-of-done.md) | Definition of Done |

## Single Source of Truth

- **Вимоги** → `architecture/SSD.md` (єдине джерело функціональних вимог FR-XX)
- **Архітектура** → `architecture/SDD.md` (компоненти, API)
- **Інфраструктура** → `architecture/ISD.md`
- **Тести** → `quality/traceability-matrix.md` посилається на ідентифікатори з `SSD.md`

> Жоден інший документ не дублює вимоги — лише посилається на них через ідентифікатори (FR-01, NFR-01 тощо).

## Версійність

| Версія | Дата | Опис змін |
|--------|------|-----------|
| v1.0 | 2025-01-01 | Початковий реліз документації |
| v1.1 | 2025-03-15 | Додано ISD, оновлено API-ендпоінти |

## Правила оновлення документації

1. Будь-яка зміна вимог → оновлення `SSD.md` → Pull Request з описом змін.
2. Зміна архітектури → оновлення `SDD.md`, за потреби `ISD.md`.
3. Нові функції → оновлення `traceability-matrix.md` з новими тест-кейсами.
4. Версія документації збільшується при кожному стабільному релізі системи.

## Генерація сайту документації

```bash
# Встановлення MkDocs
pip install mkdocs mkdocs-material

# Локальний перегляд
mkdocs serve

# Генерація статичного сайту
mkdocs build
```

Згенерований сайт розміщується у папці `site/`.
