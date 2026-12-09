# Заметки по выполнению lab8 (Xano)

Файл фиксирует реальные проблемы, возникшие при настройке workspace, и их решения.
Секреты (PAT, пароли) в репозиторий не добавлялись.

## Доступ

- Использовался free-tier instance `x8ki-letl-twmt.n7.xano.io`.
- Существующий workspace переименован в `lab8-kunda-api` (на free tier доступен
  только один workspace).
- Схема и эндпоинты загружались через Xano CLI (XanoScript), проверка —
  реальными HTTP-запросами; UI использовался для Swagger, скриншотов и
  тестовой отправки письма.

## Проблемы и решения

| Проблема | Решение |
|---|---|
| `null` в `items` таблицы ломает импорт (`QueryException`) | одинаковый набор ключей у всех seed-записей; `final_cost`, `completed_at`, `notes` дозаполнены через PATCH |
| `sort = $sorting` → `Invalid kind for sort - assign:var` | сортировка четырьмя ветками `conditional` с литеральными `sort = {...}` |
| `db.patch data = $var` → `Invalid kind for data - assign:var`; `|set:...|ternary` → `Invalid pipe.` | PATCH собран из условных `db.edit` с литеральными `data` |
| `status == null || ... == $input.status` возвращал 0 записей | заменено на `$db.kunda_repair_orders.status ==? $input.status` |
| `int mechanic_id? filters=min:1` падал без значения | фильтр убран |
| `/docs:kunda` и `/api:kunda/docs` отдают 404 | включён workspace-wide Swagger; публичная страница `api:workspace:qQoO0FeL`, JSON группы — `apispec:kunda:v1?type=json` |
| Глобальная документация workspace выключена | включена через Metadata API (`PUT /workspace/{id}`, `swagger: true`), группы отмечены в модальном окне Swagger |
| Тестовые таблицы остались после экспериментов | удалены через `xano workspace push --sync --delete` после dry-run |

## Проверки

- list: `itemsTotal=12`, `pageTotal=3` при `per_page=5`, работают `status` и `sort`;
- PATCH переводит заявку в `completed` и проставляет `completed_at`;
- POST создаёт заявку, DELETE удаляет её, повторный GET возвращает 404;
- `GET /kunda/clients/1/repair-orders` возвращает 2 заявки клиента;
- email: одна реальная отправка на `kakaha710@gmail.com`, ответ
  `{"success":true,"to":"kakaha710@gmail.com","order_id":7,"message":"Email sent successfully"}`.
