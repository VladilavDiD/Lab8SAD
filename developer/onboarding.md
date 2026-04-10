# Онбординг розробника

**Аудиторія:** Backend та Frontend розробники  
**Оновлено:** 2025-03-15  

---

## 1. Вимоги до середовища

- Node.js 20+
- Docker Desktop
- Git
- AWS CLI (для роботи з staging/production)

---

## 2. Локальне розгортання

```bash
# 1. Клонувати репозиторій
git clone https://github.com/org/learning-platform.git
cd learning-platform

# 2. Скопіювати конфігурацію
cp .env.example .env

# 3. Запустити всі сервіси через Docker Compose
docker compose up -d

# 4. Перевірити стан сервісів
docker compose ps
```

Після запуску:

- Вебзастосунок: `http://localhost:3000`
- API Gateway: `http://localhost:8080`
- Grafana (моніторинг): `http://localhost:3001`

---

## 3. Структура репозиторію

```
learning-platform/
├── services/
│   ├── auth-service/
│   ├── course-service/
│   ├── payment-service/
│   ├── progress-service/
│   ├── media-service/
│   └── notification-service/
├── frontend/
├── infrastructure/
│   └── terraform/
├── docs/               ← документація (цей репозиторій)
└── docker-compose.yml
```

---

## 4. Гілкова модель (Git Flow)

| Гілка | Призначення |
|-------|-------------|
| `main` | Стабільний код, деплой на production |
| `develop` | Основна гілка розробки |
| `feature/*` | Нові функції |
| `bugfix/*` | Виправлення помилок |
| `release/*` | Підготовка до релізу |

---

## 5. Правила оновлення документації

1. При зміні API — оновити таблицю ендпоінтів у [../architecture/SDD.md](../architecture/SDD.md).
2. При зміні вимог — оновити [../architecture/SSD.md](../architecture/SSD.md) та матрицю простежуваності.
3. Документація оновлюється у тому ж Pull Request, що і код.
4. Reviewer перевіряє актуальність документації разом із кодом.

---

## 6. Корисні посилання

- [SSD — Специфікація системи](../architecture/SSD.md)
- [SDD — Архітектура](../architecture/SDD.md)
- [ISD — Інфраструктура](../architecture/ISD.md)
- [Test Strategy](../quality/test-strategy.md)
