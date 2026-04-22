# Проектування автоматизації документації в CI/CD

## 1. Артефакти документації
- **API-документація**: Згенерований Swagger UI з файлу `openapi.yaml`.
- **UI-документація**: Зібраний статичний сайт Storybook для frontend-компонентів.
- **SDD/ISD Документація**: Markdown-сайт на базі Docusaurus/MkDocs (загальний сайт з ЛР-8).

## 2. Тригери генерації (GitHub Actions)
- **`push` у `feature/*` гілку**: Запускається лише перевірка (linting) OpenAPI та збірка на помилки.
- **`push` / `merge` у `main`**: Запускається повний пайплайн генерації та деплою.

## 3. Послідовність кроків pipeline
1. **Checkout**: Завантаження коду репозиторію.
2. **OpenAPI Linting**: Валідація `openapi.yaml` (наприклад, за допомогою `spectral-cli`).
3. **Build Swagger**: Генерація статичних HTML/CSS для Swagger UI.
4. **Build Storybook**: Виконання команди `npm run build-storybook`.
5. **Build Docs Site**: Генерація основного сайту документації.
6. **Publish**: Завантаження всіх трьох артефактів на GitHub Pages за допомогою `actions/deploy-pages`.

## 4. Місце публікації
- **Платформа**: GitHub Pages (`https://vladilavdid.github.io/Lab9SAD/`)
- **Структура**:
  - Головна: `/`
  - Swagger API: `/api-docs`
  - Storybook UI: `/storybook`

## 5. Політика Versioning
- Версія API-документації жорстко прив'язана до версії продукту (вказана у `openapi.yaml`).
- **Minor update (1.1.0)**: Додавання нових ендпоінтів (без ламання існуючих).
- **Major update (2.0.0)**: Breaking changes (видалення полів, зміна форматів). Вимагає публікації документації у новій піддиректорії `/v2/api-docs`.