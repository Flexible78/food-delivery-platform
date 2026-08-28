# Food Delivery Platform

[![Python CI](https://github.com/Flexible78/food-delivery-platform/actions/workflows/python-ci.yml/badge.svg)](https://github.com/Flexible78/food-delivery-platform/actions/workflows/python-ci.yml)

Распределённая платформа заказа и доставки еды, построенная как мультисервисная система на AWS.

Этот репозиторий — **точка входа в портфолио**: обзор платформы, полная техническая
документация, реализация serverless **Order Service** (мой основной вклад) и материалы
для защиты проекта на собеседовании.

---

## Что внутри

| Путь | Содержимое |
|---|---|
| [`docs/`](docs/) | Полная техническая документация: архитектура, потоки, модель данных, деплой, OpenAPI |
| [`docs/defense/`](docs/defense/) | Материалы защиты: план презентации, слайды (RU/HE/EN), подготовка к вопросам, диаграммы |
| [`src/`](src/) | Исходный код **Order Service** — Lambda-обработчики Python 3.12, модули, общая инфраструктура |
| [`orchestration/`](orchestration/) | Определения state machine AWS Step Functions (ASL) |
| [`scripts/`](scripts/) | Локальный запуск, упаковка Lambda, проверка секретов, SQL |
| [`tests/`](tests/) | pytest-тесты обработчиков, схем и state machine |

## Обзор системы

У платформы три роли — клиент, курьер и ресторан — у каждой свой веб-интерфейс.
За ними стоят backend-сервисы, каждый владеет своими данными и деплоится независимо.
Синхронная связь — по HTTP, асинхронные доменные события — через EventBridge / SNS / SQS.
Ни один сервис не читает базу другого напрямую.

| Слой | Сервис | Runtime |
|---|---|---|
| Backend | **Order Service** *(этот репозиторий)* | Python 3.12, AWS Lambda + Step Functions |
| Backend | Menu / Restaurant Service | Node.js, контейнер |
| Backend | Delivery Service | Python FastAPI, ECS Fargate |
| Backend | Recommendation agents | Python, контейнер |
| Frontend | Приложения клиента / курьера / ресторана | Next.js, TypeScript |

## Order Service — мой вклад

Serverless по дизайну: каждая единица работы — Lambda-обработчик, а последовательность
шагов задаёт Step Functions, а не код.

```mermaid
flowchart LR
  A[HTTP API] --> B[create_order]
  B --> C[SF: order-creation]
  C --> D[validate_order]
  D --> E[resolve_delivery_address]
  E --> F[create_order_step]
  F --> G[create_payment_session]
  G --> H[PayPal approval link]
  H -. webhook .-> I[paypal_webhook]
  I --> J[SF: payment-confirmation]
  J --> K[verify_payment]
  K --> L[mark_payment_result]
  L --> M[publish_order_event]
  M --> N[EventBridge order.paid / order.payment_failed]
```

**Поток создания заказа** — `validate_order` (корзина против Menu Service) →
`resolve_delivery_address` (создать или проверить адрес) → `create_order_step`
(снимок цен, подсчёт сумм, сохранение заказа + позиций + первой записи истории статусов) →
`create_payment_session` (ссылка на оплату в PayPal).

**Поток подтверждения оплаты** — `paypal_webhook` (сначала проверка подписи) →
`verify_payment` (сверка платежа провайдера с сохранённой сессией) →
`mark_payment_result` (идемпотентный переход в PAID / FAILED) → `publish_order_event`
(доменные события в EventBridge для сервисов доставки, уведомлений и аналитики).

### Ключевые инженерные решения

- **Чистая слоистость** — тонкие Lambda-обработчики; бизнес-логика в модулях, разбитых
  на `api`, `model`, `service`, `repository`, `validation`, `client`.
- **Явная персистентность** — SQLAlchemy Core с идемпотентным upsert заказа, позиций и
  истории статусов; сознательно ушли от SDK вендора к чистому SQL ради контроля и тестируемости.
- **Конфигурация vs секреты** — одна точка входа: значения из AWS Secrets Manager, затем
  из окружения. Учётные данные никогда не попадают в env-переменные, логи и вывод CI;
  передаётся только ARN секрета.
- **Валидация на границе** — Pydantic v2-схемы на входе каждой Lambda, структурированная
  ошибка `AppError` с HTTP-статусом, кодом и сообщением.
- **Идемпотентность по дизайну** — переходы по оплате и записи истории статусов устойчивы
  к повторам, которые неизбежно дают Step Functions и вебхуки.
- **Инфраструктура как код** — обе state machine — версионированные ASL-определения,
  рендерящиеся с реальными ARN Lambda при деплое.

## Структура репозитория

```text
src/
  lambdas/     папка на каждую Lambda
  modules/     модули: orders, payments, menu, events, orchestration
  shared/      config, db, errors, http, aws clients, utils
orchestration/ определения Step Functions (ASL)
scripts/       локальный запуск и упаковка Lambda
tests/         pytest-тесты и фикстуры событий
docs/          документация и материалы защиты
```

Полный указатель документации — в [`docs/`](docs/).

## Локальная разработка

```bash
python -m venv .venv
.venv/Scripts/activate        # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
python scripts/invoke_local.py get_order_by_id tests/fixtures/events/get-order-by-id.json
```

## Тесты и качество

```bash
pytest -q
ruff format src scripts
ruff check src scripts
```

Набор тестов работает офлайн за секунды — AWS-вызовы замоканы.

## CI/CD

GitHub Actions упаковывает каждую Lambda и общий слой зависимостей, получает роль AWS
через OIDC (без долгоживущих ключей), рендерит обе state machine с реальными ARN Lambda
и настраивает маршруты HTTP API и права вызова. Воркфлоу запускается вручную: окружение
AWS было намеренно выключено после MVP-демо, чтобы не нести затраты, и может быть
воссоздано из этого репозитория по требованию.

## Технологический стек

**Python 3.12 · AWS Lambda · Step Functions · API Gateway · EventBridge · Secrets Manager ·
PostgreSQL · SQLAlchemy Core · Pydantic v2 · PayPal REST API · pytest · ruff · GitHub Actions**

## Статус проекта

MVP был сдан и продемонстрирован end-to-end; окружение AWS затем намеренно выключено.
Известные пробелы (описаны в [`docs/PROJECT_DOCUMENTATION.md`](docs/PROJECT_DOCUMENTATION.md)):
пока нет авторизации на API, нет интеграционных тестов против реальной БД, заглушены
эндпоинты отмены и статуса заказа, нет CloudWatch-алертов на упавшие исполнения.

## Документация

- [Указатель документации](docs/) — архитектура, потоки, модель данных, конфигурация, деплой, тесты
- [Проектная документация](docs/PROJECT_DOCUMENTATION.md) — полный технический справочник
- [Разбор потоков](docs/FLOW-EXPLAINED.md) — пошаговое объяснение обеих state machine
- [OpenAPI-спецификация](docs/openapi.yaml) — машинно-читаемый контракт API
- [Материалы защиты](docs/defense/) — план презентации, слайды (RU/HE/EN), подготовка к вопросам
