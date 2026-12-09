# Лабораторная работа №8. Xano

**Студент:** Кунда Иван, группа УИР-241  
**Workspace:** `lab8-kunda-api` (Xano, free tier)  
**Предметная область:** учёт заявок на ремонт велосипедов в мастерской **Kunda**  
**Базовый URL API:** <https://x8ki-letl-twmt.n7.xano.io/api:kunda>  
**Публичный Swagger (UI):** <https://x8ki-letl-twmt.n7.xano.io/api:workspace:qQoO0FeL>  
**OpenAPI JSON (workspace):** <https://x8ki-letl-twmt.n7.xano.io/apispec:workspace:qQoO0FeL?type=json>  
**OpenAPI JSON (группа `Kunda`):** <https://x8ki-letl-twmt.n7.xano.io/apispec:kunda:v1?type=json>  
**Экспорт workspace:** [`../exports/lab8-kunda.zip`](../exports/lab8-kunda.zip) (исходный архив Xano — [`lab8-kunda-export.tar.gz`](../exports/lab8-kunda-export.tar.gz))

---

## 1. Предметная область

Мастерская **Kunda** принимает велосипеды в ремонт. Клиент привозит велосипед,
механик диагностирует неисправность, заявка проходит статусы от `new` до
`completed`/`cancelled`, фиксируется предварительная и итоговая стоимость,
признак оплаты и дата завершения. Отдельный эндпоинт отправляет клиенту письмо
с данными заявки.

## 2. Модель данных

В workspace четыре таблицы. Связи реализованы через reference-поля типа
`int { table = "..." }`.

| Таблица | Назначение | Поля |
|---|---|---|
| `kunda_clients` | клиенты мастерской | `id` (int), `created_at` (timestamp), `full_name` (text), `email` (email), `phone` (text), `address` (text), `notes` (text) |
| `kunda_bikes` | велосипеды клиентов | `id`, `created_at`, `client_id` → `kunda_clients`, `brand` (text), `model` (text), `bike_type` (enum: road/mountain/city/bmx/hybrid/electric), `serial_number` (text, unique), `color` (text) |
| `kunda_mechanics` | механики | `id`, `created_at`, `full_name` (text), `email` (email, unique), `specialization` (text), `is_active` (bool), `experience_years` (int), `hourly_rate` (decimal) |
| `kunda_repair_orders` | заявки на ремонт | `id`, `created_at`, `client_id` → `kunda_clients`, `bike_id` → `kunda_bikes`, `mechanic_id` → `kunda_mechanics`, `problem_description` (text), `status` (enum), `priority` (enum), `estimated_cost` (decimal), `final_cost` (decimal), `is_paid` (bool), `completed_at` (timestamp), `notes` (text) |

Связи:

- `kunda_bikes.client_id` → `kunda_clients.id`;
- `kunda_repair_orders.client_id` → `kunda_clients.id`;
- `kunda_repair_orders.bike_id` → `kunda_bikes.id`;
- `kunda_repair_orders.mechanic_id` → `kunda_mechanics.id` (необязательная).

Использованные типы полей: `text`, `integer`, `decimal`, `boolean`, `timestamp`,
`enum`, `email`, `reference` (`int` + `table`). Это покрывает требование
«text / integer / decimal / boolean / timestamp / enum / reference».

Записей в таблицах: `kunda_clients` — 10, `kunda_bikes` — 10,
`kunda_mechanics` — 10, `kunda_repair_orders` — 12.

## 3. Промпт для ИИ, ответ и что исправлено

### Промпт

> Придумай уникальную предметную область для учебного бэкенда на Xano.
> Нужно 3–4 связанные таблицы, минимум 3 связи reference, поля типов text,
> integer, decimal, boolean, timestamp, enum и reference. Опиши модель данных
> и предложи REST-эндпоинты для CRUD одной главной таблицы: список с пагинацией,
> фильтром и сортировкой, получение по id, создание, частичное обновление,
> удаление, а также получение заявок конкретного клиента. Укажи, где нужны
> path- и query-параметры. Добавь эндпоинт отправки email через встроенный
> Email Xano с проверками существования заявки и адреса получателя.

### Что сгенерировал ИИ

- Предметную область «учёт заявок на ремонт велосипедов в мастерской Kunda».
- Четыре таблицы и связи, перечисленные выше.
- Набор эндпоинтов `GET/POST/PATCH/DELETE /kunda/repair-orders...`,
  `GET /kunda/clients/{client_id}/repair-orders`,
  `POST /kunda/repair-orders/{order_id}/send-email`.
- XanoScript-заготовки таблиц (с seed-данными) и эндпоинтов.

### Что пришлось исправить после проверки

1. **Seed-данные и `null`.** XanoScript не принимает литерал `null` в `items`
   таблицы (падал импорт с `QueryException`). Оставил одинаковый набор ключей
   у всех записей, а `final_cost`, `completed_at`, `notes` дозаполнил через
   реальные `PATCH`-запросы.
2. **Динамическая сортировка.** `sort = $sorting` в `db.query` даёт
   `Invalid kind for sort - assign:var`. Сортировка реализована четырьмя
   ветками `conditional` с литеральными `sort = {created_at: "asc"}` и т.п.
3. **PATCH.** `db.patch` с `data = $var` не принимает переменную
   (`Invalid kind for data - assign:var`), а вариант с `|set:...|ternary`
   падал в рантайме (`Invalid pipe.`). PATCH собран из набора условных
   `db.edit` с литеральными `data`; при статусе `completed` выставляется
   `completed_at: "now"`.
4. **Опциональный фильтр.** Конструкция `status == null || ... == $input.status`
   возвращала 0 записей; заменена на `$db.kunda_repair_orders.status ==? $input.status`.
5. **Валидация `mechanic_id`.** Фильтр `min:1` у необязательного целого
   срабатывал при отсутствии значения; убран.
6. **Swagger.** Глобальная документация workspace была выключена, а
   групповая страница `/docs:kunda` в текущей версии UI отдавала 404.
   Включил workspace-wide Swagger через Metadata API и использовал публичную
   страницу `api:workspace:qQoO0FeL`; спецификация группы доступна отдельно
   в JSON.

## 4. Эндпоинты

| Метод | Путь | Параметры | Назначение |
|---|---|---|---|
| GET | `/kunda/repair-orders` | `page`, `per_page`, `status`, `sort` | список с пагинацией, фильтром и сортировкой + metadata |
| GET | `/kunda/repair-orders/{order_id}` | path `order_id` | одна заявка, 404 если нет |
| POST | `/kunda/repair-orders` | JSON body | создание заявки, значения по умолчанию |
| PATCH | `/kunda/repair-orders/{order_id}` | path + JSON body | частичное обновление |
| DELETE | `/kunda/repair-orders/{order_id}` | path `order_id` | удаление, `{success, order_id}` |
| GET | `/kunda/clients/{client_id}/repair-orders` | path + `page`, `per_page` | все заявки клиента |
| POST | `/kunda/repair-orders/{order_id}/send-email` | path + JSON `{to, subject?, message?}` | письмо с данными заявки |

### Проверка реальными запросами

- `GET /repair-orders?page=1&per_page=5` → `itemsTotal: 12`, `pageTotal: 3`,
  `nextPage: 2`; в ответе 5 заявок и поля метаданных.
- `GET /repair-orders?status=new&sort=estimated_cost_desc` → только `new`,
  порядок 2000 → 1500.
- `GET /clients/1/repair-orders` → `itemsTotal: 2` (заявки №1 и №11).
- `POST /repair-orders` → создана заявка `id: 13`.
- `PATCH /repair-orders/7` → `status: completed`, `final_cost: 2400`,
  `completed_at` заполнен.
- `DELETE /repair-orders/13` → `{"success": true, "order_id": 13}`;
  повторный `GET /repair-orders/13` и `GET /repair-orders/9999` →
  `ERROR_CODE_NOT_FOUND` (404).

## 5. Скриншоты

### 01. Dashboard workspace

![Dashboard workspace lab8-kunda-api](../screenshots/01-dashboard.png)

Dashboard workspace `lab8-kunda-api` со статистикой реальных запросов.

### 02. Схема данных (entity model)

![Схема таблиц и связей](../screenshots/02-entity-model.png)

Схема таблиц и полей (режим связей).

### 03. Таблица `kunda_repair_orders`

![Реальные записи kunda_repair_orders](../screenshots/03-database.png)

Реальные записи `kunda_repair_orders` в Database.

### 04. Эндпоинты группы `Kunda`

![7 эндпоинтов группы Kunda](../screenshots/04-endpoints.png)

7 эндпоинтов группы `Kunda`.

### 05. Публичный Swagger

![Swagger UI со всеми эндпоинтами](../screenshots/05-swagger.png)

Публичный Swagger со всеми эндпоинтами и фамилией Kunda.

### 06. Эндпоинт отправки email

![Function stack эндпоинта send-email](../screenshots/06-email-endpoint.png)

Function stack эндпоинта отправки email.

### 07. Реальный ответ отправки email

![Ответ 200 с success: true](../screenshots/07-email-response.png)

Реальный ответ `200` с `success: true`.

## 6. Ачивки

### Ачивка 2: Пагинация и сортировка

`GET /kunda/repair-orders` принимает `page`, `per_page` (1–100), `status`
(enum) и `sort` (`created_at_desc`, `created_at_asc`,
`estimated_cost_asc`, `estimated_cost_desc`). Ответ содержит `items`,
`itemsReceived`, `curPage`, `nextPage`, `prevPage`, `perPage`, `itemsTotal`,
`pageTotal`. Проверено на реальных данных: 12 заявок, 3 страницы по 5.

### Ачивка 6: Отправка email

Реализован `POST /kunda/repair-orders/{order_id}/send-email` через встроенный
сервис Xano (`util.send_email`, `service_provider = "xano"`).

Настройки и проверки:

- `order_id` — path-параметр, заявка ищется в `kunda_repair_orders`;
  если не найдена — precondition с `notfound`;
- `to` — обязательный email, нормализуется (`trim|lower`);
- `subject` и `message` — необязательные; если не переданы, формируются
  автоматически из данных заявки: клиент, телефон, бренд/модель велосипеда,
  серийный номер, статус, приоритет, описание, предварительная стоимость;
- письмо отправляется встроенным Email Xano, без внешних сервисов;
- free tier: лимит 100 писем, отправка разрешена только на admin-адрес
  (`kakaha710@gmail.com`).

Выполнена **ровно одна** тестовая отправка (09.12.2026, 06:39:53 UTC) через
Swagger UI, заявка №7. Реальный ответ:

```json
{
  "success": true,
  "to": "kakaha710@gmail.com",
  "order_id": 7,
  "message": "Email sent successfully"
}
```

Ответ также сохранён в [`email-response.json`](email-response.json).
Скриншоты: [`06-email-endpoint.png`](../screenshots/06-email-endpoint.png),
[`07-email-response.png`](../screenshots/07-email-response.png).

> Ачивка 2 и Ачивка 6 реализованы и подтверждены реальными запросами;
> остальные ачивки не заявляются.

## 7. Ключевые AI-промпты

1. «Придумай предметную область для Xano: мастерская велосипедов, 4 таблицы,
   связи reference, поля всех базовых типов, CRUD-эндпоинты и пагинация».
2. «Сгенерируй XanoScript для четырёх таблиц с seed-данными (по 10–12 записей),
   без null в items; связи через `int { table = "..." }`».
3. «Собери PATCH-эндпоинт XanoScript, который частично обновляет заявку и
   выставляет `completed_at` при переходе в `completed`; учти, что
   `db.patch data = $var` не поддерживается».
4. «Сделай эндпоинт отправки email через встроенный Email Xano: проверки
   заявки и адреса, автоматическая тема и текст с данными заявки, ответ
   `{success, to, order_id, message}`».
5. «Объясни, как включить публичный Swagger для workspace через Metadata API
   и почему `api:kunda/docs` возвращает 404».

## 8. Освоенные компоненты Xano

- workspace, API groups и canonical URL;
- таблицы, типы полей, enum, reference-связи, индексы (включая unique);
- seed-данные и импорт схемы через XanoScript / Xano CLI;
- `db.get`, `db.query`, `db.add`, `db.edit`, `db.patch`, `db.delete`;
- пагинация и metadata (`paging`), фильтрация и сортировка;
- `precondition` и коды ошибок (`notfound`, `inputerror`);
- `var`, `conditional`, конкатенация строк;
- `util.send_email` со встроенным провайдером Xano;
- публичный Swagger/OpenAPI, Try it out / Execute;
- Metadata API: обновление workspace и API group, OpenAPI spec, экспорт архива;
- Xano CLI: pull/push, `--dry-run`, `--sync --delete`.

## 9. Ограничения free tier

- один workspace и один instance — пришлось переименовать существующий
  workspace, а не создавать новый;
- встроенный Email Xano: не более 100 писем и отправка только на
  admin-адрес, поэтому тестовая отправка сделана на `kakaha710@gmail.com`;
- Triggers/Middleware на free tier недоступны — логика реализована внутри
  эндпоинтов;
- глобальная Swagger-документация workspace по умолчанию выключена;
  групповая страница `/docs:kunda` в UI отдавала 404, поэтому использована
  workspace-wide документация (при этом JSON-спецификация группы доступна);
- ограничения XanoScript: сортировка только литеральным объектом,
  `db.patch` не принимает `data` из переменной, `null` в seed-items ломает
  импорт.

## 10. Выводы

Xano позволяет быстро собрать рабочий backend без написания серверного кода:
таблицы, reference-связи, CRUD-эндпоинты и Swagger генерируются автоматически.
Основная сложность — не создание схемы, а отладка поведения XanoScript:
часть привычных конструкций (динамическая сортировка, `db.patch` с переменной,
`null` в seed-данных) работает иначе, чем ожидает ИИ, и требует проверки
реальными запросами. Встроенный Email и публичный Swagger удобны, но на free
tier ограничены административным адресом и лимитом писем. В итоге все
обязательные сущности, связи, эндпоинты и достижения проверены вживую, а
workspace экспортирован и приложен к отчёту.
