# SDD — Software Design Document

**Версія:** 1.1  
**Дата:** 2025-03-15  
**Статус:** Затверджено  

> Цей документ описує архітектуру та компоненти системи. Вимоги, реалізацію яких описано тут, визначені у [SSD.md](SSD.md).

---

## 1. Архітектурний стиль

Система побудована за **мікросервісною архітектурою**. Кожен мікросервіс відповідає за окрему бізнес-область і взаємодіє з іншими через REST API. Зовнішні клієнти (вебзастосунок, мобільний застосунок) звертаються виключно до **API Gateway**.

Переваги обраного підходу:

- незалежне масштабування кожного сервісу;
- ізольоване розгортання без впливу на інші компоненти;
- можливість використання різних технологій у різних сервісах.

---

## 2. Перелік компонентів

| Компонент | Призначення |
|-----------|-------------|
| API Gateway | Єдина точка входу. Маршрутизація запитів, перевірка JWT-токенів |
| Auth Service | Реєстрація, вхід, видача та перевірка JWT-токенів |
| User Service | Управління профілями користувачів |
| Course Service | Створення і редагування курсів, управління лекціями і тестами |
| Payment Service | Обробка платежів через Stripe та LiqPay |
| Progress Service | Відстеження прогресу студента, видача сертифікатів |
| Media Service | Завантаження, зберігання і стрімінг відеоматеріалів |
| Notification Service | Надсилання email та push-сповіщень |
| PostgreSQL | Реляційна база даних |
| Redis | Кеш для сесій і часто запитуваних даних |
| S3-сховище | Зберігання відеофайлів та матеріалів курсів |

---

## 3. Взаємодія між компонентами

```
Клієнт (Browser / Mobile)
        │
        ▼
   API Gateway  ──── Auth Service (перевірка JWT)
        │
   ┌────┼────────────┬──────────────┐
   ▼    ▼            ▼              ▼
 User  Course    Payment        Progress
Service Service   Service        Service
   │      │            │              │
   └──────┴────────────┴──────────────┘
                    │
              PostgreSQL / Redis
                    │
         Media Service ──── S3
                    │
         Notification Service (async via RabbitMQ)
```

- **Синхронна взаємодія:** REST API між Gateway і мікросервісами.
- **Асинхронна взаємодія:** RabbitMQ для Notification Service (надсилання листів, push).

---

## 4. API-ендпоінти

| Метод | Ендпоінт | Сервіс | Опис | Вимога |
|-------|----------|--------|------|--------|
| POST | `/api/auth/register` | Auth Service | Реєстрація нового користувача | FR-01 |
| POST | `/api/auth/login` | Auth Service | Вхід, отримання JWT | FR-01 |
| GET | `/api/courses` | Course Service | Каталог курсів з пошуком | FR-03 |
| POST | `/api/courses` | Course Service | Створення курсу (викладач) | FR-02 |
| GET | `/api/courses/{id}` | Course Service | Деталі курсу | FR-03 |
| PUT | `/api/courses/{id}` | Course Service | Редагування курсу | FR-02 |
| POST | `/api/payments/checkout` | Payment Service | Оплата доступу | FR-04 |
| GET | `/api/progress/{courseId}` | Progress Service | Прогрес студента | FR-06 |
| POST | `/api/progress/{courseId}/complete` | Progress Service | Позначення лекції як переглянутої | FR-05 |
| GET | `/api/certificates/{courseId}` | Progress Service | Отримання сертифіката | FR-07 |

---

## 5. Технологічний стек

| Шар | Технологія |
|-----|------------|
| Backend | Node.js (NestJS) |
| Frontend | React + TypeScript |
| База даних | PostgreSQL 15 |
| Кеш | Redis 7 |
| Черга | RabbitMQ |
| Контейнеризація | Docker + Kubernetes |

---

## 6. Пов'язані документи

- Вимоги → [SSD.md](SSD.md)
- Інфраструктура → [ISD.md](ISD.md)
