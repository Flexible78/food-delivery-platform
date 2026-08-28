# 🛡 Skills Defense — DevOps / Infrastructure Engineer

> Личный файл подготовки к собеседованию. Основан на реальных проектах из GitHub-профиля.
> Формат: **навык → где показан → как защищать → возможный вопрос интервьюера**.

---

## 0. Позиционирование (30-секундный питч)

> Готовить на русском, иврите и английском.

**RU:** «Я — инженер инфраструктуры с фокусом на serverless и CI/CD. Основной проект —
распределённая платформа доставки еды на AWS: 14 Lambda-функций, 2 state machine
Step Functions, EventBridge, секреты через Secrets Manager, деплой через GitHub
Actions + OIDC без хранения долгоживущих ключей. Владею Python, SQL, Linux,
Git, Docker, GitHub Actions, базово Kubernetes и Terraform, понимаю IAM, сети и
мониторинг. Умею доводить систему до сквозного демо и писать документацию, по
которой проект можно развернуть заново.»

**EN:** "I'm an infrastructure engineer focused on serverless and CI/CD. My main
project is a distributed food-delivery platform on AWS: 14 Lambda functions, 2 Step
Functions state machines, EventBridge, secrets via Secrets Manager, deployment
through GitHub Actions + OIDC with no long-lived keys. I work with Python, SQL,
Linux, Git, Docker, GitHub Actions, and have a working knowledge of Kubernetes and
Terraform. I understand IAM, networking and monitoring, and I can take a system
from zero to a working end-to-end demo with documentation that lets you rebuild it."

---

## 1. Карта навыков → доказательства

### Ядро DevOps (главное для вакансии)

| # | Навык | Где показан | Как защищать (2-3 предложения) |
|---|---|---|---|
| 1 | **CI/CD (GitHub Actions)** | `food-delivery-platform/.github/workflows/` — `python-ci.yml` (lint + test + secrets check), `deploy-step-functions.yml` (паковка Lambda, OIDC-ассюм роли, рендер ASL с реальными ARN) | «Два воркфлоу: качество на каждый push, деплой вручную. CI зелёный: ruff + 166 pytest. Деплой собирает 3 zip, подставляет реальные ARN в state machine через jq». |
| 2 | **OIDC / секьюрный деплой** | README + `deploy-step-functions.yml` | «GitHub Actions ассюмит AWS-роль через OIDC — в GitHub нет ни одного долгоживущего ключа AWS. Роль деплойера узкая: только lambda:UpdateFunctionCode и states:CreateStateMachine». |
| 3 | **Serverless (Lambda + Step Functions)** | `src/lambdas/` (14 функций), `orchestration/*.asl.json` | «Каждая единица работы — Lambda; оркестрация — state machine, не код. Две машины: order-creation (секунды, синхронная) и payment-confirmation (асинхронная, webhook)». |
| 4 | **Ивент-архитектура** | EventBridge, SNS/SQS, `publish_order_event` | «Сервисы общаются через доменные события order.paid / order.payment_failed. Никто не читает чужую БД». |
| 5 | **Секреты (Secrets Manager)** | `src/shared/config/secrets.py`, `check_secrets.py` | «Секреты в AWS Secrets Manager, в коде и ENV — только ARN. Проверка на CI ищет захардкоженные ключи. Креды не попадают в логи и CI-вывод». |
| 6 | **Идемпотентность / отказоустойчивость** | `upsert_order_with_items` (ON CONFLICT, delete-then-insert, NOT EXISTS), retry в ASL | «Повторный запуск шага не даёт дублей. Step Functions Catch + экспоненциальный backoff (1→2→4 сек)». |
| 7 | **PostgreSQL + SQL** | Knex/`pg` в chinook-explorer-be, SQLAlchemy Core в order-service | «Пишу явный SQL через SQLAlchemy Core вместо ORM — контроль над запросами и холодным стартом Lambda». |
| 8 | **Python (автоматизация)** | весь стек LECTA/KATAV/food-delivery, скрипты пакования | «Python 3.12: Lambda-хендлеры, скрипты пакования, тесты (pytest, mock), ruff». |
| 9 | **Docker** | контейнеризованные сервисы платформы (menu/delivery), Dockerfile в проектах | «Понимаю слои, .dockerignore, multistage, healthcheck; для Lambda использую layers вместо контейнеров, где это выгодно». |
| 10 | **Linux / bash** | ежедневная работа, `scripts/`, деплой-шаги, jq | «Свободно работаю в терминале: git, jq, grep, системные процессы, переменные окружения, порты». |

### Вторичные навыки (показать осведомлённость)

| # | Навык | Где/как показан | Как защищать |
|---|---|---|---|
| 11 | **Terraform / IaC** | в платформе инфраструктура декларативная (ASL-определения, GitHub Actions); настройки OIDC | «State machines — код (ASL), деплой — код (workflow). Изучаю Terraform — могу описать принципы: state, plan/apply, modules, remote backend». |
| 12 | **Kubernetes** | контейнерные сервисы (menu/delivery/ECS) | «Понимаю pod/deployment/service/ingress, probes, ресурсы, RBAC. В проекте использовал ECS Fargate как управляемый вариант, K8s — следующий шаг». |
| 13 | **Мониторинг** | CloudWatch (метрики Errors/Duration/Throttles), алерты → Slack/PagerDuty в QA-prep | «Метрики по каждой Lambda, алерты на failed executions, алерты при недоставке webhook». |
| 14 | **Сети** | API Gateway, VPC, IAM, TLS | «Понимаю HTTP(S), DNS, порты, CIDR, SG/NACL, разницу public/private subnet». |
| 15 | **Git / работа в команде** | 4 репозитория консолидированы в один, git history, .gitignore, OIDC | «Чистые коммиты, убираю секреты и .env из истории, документирую флоу». |

---

## 2. Готовые ответы на типичные DevOps-вопросы

### Q: Расскажи про свой главный проект
**A (RU):** «Платформа доставки еды: 3 роли (клиент, курьер, ресторан), каждый со
своим фронтендом, за ними — бэкенд-сервисы. Мой вклад — Order Service: serverless
на AWS. HTTP-запросы → API Gateway → Lambda `create_order` → Step Functions.
Первая машина: validate_order → resolve_delivery_address → create_order_step →
create_payment_session (PayPal). Вторая: webhook → verify_payment →
mark_payment_result → publish_order_event в EventBridge. Всё идемпотентно, секреты
в Secrets Manager, деплой через OIDC. 166 тестов, CI зелёный».

### Q: Почему Lambda + Step Functions, а не ECS/Kubernetes?
**A:** «Система событийная: заказ пришёл — Lambda отработала и уснула. Нет
постоянного трафика, который оправдывал бы контейнеры 24/7. Step Functions дают
встроенную оркестрацию: retry, timeout, визуальная история исполнения — без
собственного оркестрационного кода. ECS/K8s были бы перегружены для команды из
нескольких человек. Платим только за время исполнения».

### Q: Как устроен безопасный деплой?
**A:** «GitHub Actions → assume role через OIDC → без access keys в GitHub.
Workflow пакует Lambda (zip + layer), рендерит ASL с реальными ARN через jq,
создаёт/обновляет state machine и HTTP-роуты. Роли узкие: деплойер — только
нужные API, рантайм — только чтение секрета и запись логов».

### Q: Что если БД упала?
**A:** «SQLAlchemy бросает OperationalError → Catch в Step Functions → retry с
backoff 1→2→4 сек до таймаута 60 сек. Если БД восстановилась — идемпотентная
вставка (ON CONFLICT, NOT EXISTS) не даёт дублей. Если нет — исполнение Failed,
CloudWatch-алерт → PagerDuty. In-flight заказы теряются, клиент повторяет POST —
приемлемый компромисс для асинхронной архитектуры».

### Q: Как хранишь секреты?
**A:** «Secrets Manager: пароли БД, ключи PayPal. В ENV/коде/CI — только ARN.
Один entry-point (`secrets.py`) резолвит конфиг: сначала секрет из AWS, потом ENV.
Локально без AWS — обычные переменные окружения. На CI — check_secrets.py ищет
захардкоженные ключи. Никогда: ключи в коде, логах, git».

### Q: Чем занимался в последние 3 месяца?
**A:** «Довёл фуд-платформу от MVP до портфолио: консолидировал 4 репозитория в
один, перевёл код и доку на английский, починил CI (нашёл тест, который ломал
мок boto3), переключил деплой на ручной триггер, добавил pytest в CI. Параллельно —
два локальных инструмента: LECTA (TTS, аудиокниги: ffmpeg, batch, GPU/CPU) и KATAV
(STT, Faster-Whisper, полностью оффлайн)».

### Q: Мониторинг — что делал?
**A:** «CloudWatch: Errors, Duration, Throttles по каждой Lambda; алерты на
failed executions и на недоставку webhook; эскалация в Slack и PagerDuty. В
README задокументированы известные пробелы (нет алертов на failed executions —
это следующий шаг) — честность важнее выдумок».

### Q: Docker/K8s — уровень?
**A:** «Docker уверенно: слои, multistage, .dockerignore, healthcheck, compose.
Контейнерные сервисы в платформе (menu/delivery) — через ECS Fargate как
управляемый вариант. Kubernetes понимаю на уровне pod/deployment/service/ingress,
probes, RBAC, ресурсов — в активном изучении, практикуюсь локально».

### Q: Terraform знаешь?
**A:** «Инфраструктура в проекте декларативная (ASL + workflow-код), но без
Terraform. Понимаю принципы: state, plan/apply, modules, remote backend, drift.
Могу написать простые ресурсы (bucket, role, lambda) — это мой ближайший шаг
в изучении».

---

## 3. Разбор проекта под DevOps-углом (аргументы для защиты)

| Аргумент | Что говорить |
|---|---|
| **Вся система — код** | ASL state machines, workflow-деплой, тесты, доки — всё в репозитории. «Из этого репо можно воссоздать AWS-окружение по докам». |
| **Безопасность по умолчанию** | OIDC вместо ключей, ARN вместо значений, секрет-сканер в CI, .env не коммитится. |
| **Качество гейтами** | ruff + 166 pytest + check_secrets на каждый push; деплой — только вручную (осознанно). |
| **Экономика** | «AWS выключен после MVP, чтобы не горел бюджет — это инженерное решение, а не забывчивость. Восстанавливается по докам». |
| **Документация** | README-обзор, docs/ (архитектура, деплой, runbook), defense/ (слайды RU/HE/EN, QA-prep). «Интервьюер может прочитать всё сам». |
| **Честные пробелы** | Задокументированы: нет API authorizer, нет integration-тестов на реальной БД, нет CloudWatch-алертов. «Знаю, что не сделано, и что делать дальше». |

---

## 4. Честные пробелы и как их закрывать (НЕ выдумывать!)

| Пробел | Как отвечать | Как закрыть до/после собеседования |
|---|---|---|
| **Terraform** | «Понимаю принципы, пишу первые ресурсы» | Сделать `tf/` в food-delivery: S3 bucket + IAM role + Lambda через Terraform. |
| **Kubernetes** | «Уровень понимания, практика локально» | k3s/minikube: развернуть свои сервисы, написать manifests. |
| **Мониторинг реального проде** | «Метрики и алерты настроены концептуально, AWS выключен» | Настроить локально: Prometheus + Grafana на Docker-compose. |
| **Интеграционные тесты** | «Юнит-тесты есть (166), интеграционных нет — задокументировано» | Docker-compose с Postgres + pytest с реальной БД. |
| **API authorizer** | «JWT-мидлварь делал в chinook-explorer-be (Express)» | Перенести паттерн JWT+RBAC в order-service. |

---

## 5. Вопросы интервьюеру (задавать уверенно)

1. «Какая у вас инфраструктура: AWS/GCP/Azure, контейнеры или serverless, есть ли Kubernetes?»
2. «Как устроен CI/CD сейчас и что бы вы хотели улучшить в первую очередь?»
3. «Какие инструменты для IaC использует команда — Terraform, Pulumi, CloudFormation?»
4. «Как вы мониторите: Prometheus/Grafana, Datadog, CloudWatch? Кто на дежурстве по алертам?»
5. «Есть ли практика on-call и как выглядит эскалация инцидентов?»
6. «Какой самый памятный инцидент был за последний год и что изменили после него?»

---

## 6. Резюме-карточка (для ответа «что вы умеете»)

```
DevOps / Infrastructure Engineer

CI/CD ......... GitHub Actions (OIDC, без долгоживущих ключей)
Cloud .......... AWS: Lambda, Step Functions, API Gateway, EventBridge,
                 SNS/SQS, Secrets Manager, CloudWatch
IaC ............ ASL (Step Functions), workflow-as-code; изучаю Terraform
Containers ..... Docker; ECS Fargate; изучаю Kubernetes
Code ........... Python 3.12, SQL (SQLAlchemy Core, Knex/pg), TypeScript
Testing ........ pytest (166), ruff, mocks
Ops ............ Linux, bash, jq, git, логирование (pino), graceful shutdown
```

---

## 7. Фразы-маркеры (если спросят «что вы любите»)

- «Мне нравится делать системы, которые можно воссоздать из кода и доков».
- «Люблю находить и чинить корневые причины — например, нашёл тест, который
  ломал мок boto3 и ронял весь прогон».
- «Предпочитаю явный SQL вместо магии ORM — контроль и предсказуемость».
- «Честно документирую, что не сделано — это уважение к коллегам и будущему себе».

---

*Файл создан локально. Обновляй по мере роста проектов (Terraform, K8s, мониторинг).*
