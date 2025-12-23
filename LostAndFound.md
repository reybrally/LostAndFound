# Lost&Found - ТЗ (backend на Go)

## 1) Краткое описание
Lost&Found - сервис бюро находок кампуса/офиса. Пользователи публикуют объявления двух типов: **Lost (потерял)** и **Found (нашёл)**. Для снижения мошенничества выдача найденной вещи подтверждается через **claim (заявку на получение)** с доказательством владения. Есть **модерация** объявлений и **фоновая автоархивация** старых записей.

REST API + Postgres + миграции + логи + воркер/cron + тесты

---

## 2) Доменные роли
Роли:
- `user` - обычный пользователь
- `moderator` - может скрывать/удалять публикации, просматривать спорные claims
- `admin` - всё, что `moderator`, плюс управление ролями пользователей

Права:
- **Создание постов**: `user/moderator/admin`
- **Список/просмотр постов**: все аутентифицированные (или публично - по решению; по умолчанию: только с токеном)
- **Создание claim**: `user/moderator/admin`
- **Approve/Reject claim**: только автор поста `Found` (или модератор/админ)
- **Скрыть/удалить пост**: `moderator/admin`
- **Назначить роль пользователю**: только `admin`

---

## 3) Сущности и статусы

### 3.1 User
Поля:
- `id` (UUID/serial)
- `email` (unique)
- `password_hash`
- `role` (`user|moderator|admin`)
- `created_at`

### 3.2 Post 
Поля:
- `id`
- `type` (`lost|found`)
- `title` (1..120)
- `description` (1..2000)
- `category` (enum/string: `documents|electronics|clothes|keys|other`)
- `location` (0..255)
- `happened_at` (timestamp) - когда потеряли/нашли
- `status` (`active|resolved|archived|hidden|deleted`)
- `author_id`
- `created_at`, `updated_at`

Статусы:
- `active` - актуально, можно откликаться
- `resolved` - вещь возвращена/вопрос закрыт
- `archived` - устарело (автоматически по времени/неактивности)
- `hidden` - скрыто модерацией (не показывать в общих списках)
- `deleted` - мягкое удаление (не показывать, но хранить для аудита)

### 3.3 Claim (заявка на получение)
Поля:
- `id`
- `post_id`
- `claimant_id`
- `message` (доказательство владения: приметы/серийник/описание)
- `status` (`pending|approved|rejected|cancelled`)
- `created_at`, `updated_at`

- **Для одного поста может быть только один `approved` claim**.

### 3.4 AuditLog
Поля:
- `id`
- `actor_id`
- `entity` (`post|claim|user`)
- `entity_id`
- `action` (string: `post.create`, `post.hide`, `claim.approve`, etc.)
- `metadata` (jsonb)
- `created_at`

---

## 4) Бизнес-правила

BR-1. **Approve только один раз**
- Нельзя `approve` claim, если у поста уже есть `approved` claim или пост не `active`.
- Реакция: `409 conflict` с кодом ошибки.

BR-2. **Права на обработку claim**
- Approve/Reject claim может только:
  - автор поста (если `type=found`) 
  - `moderator/admin`
- Реакция: `403 forbidden`

BR-3. **Claim создаётся только на активный пост**
- Нельзя создать claim на `resolved/archived/hidden/deleted`
- Реакция: `409 conflict`

BR-4. **Автоархивирование**
- `archived` выставляет только worker/cron 
- Реакция на попытку обычного пользователя: `403`/`422`

BR-5. **Ограничение на спам-claims (пример)**
- Пользователь не может иметь > N `pending` claims одновременно (например N=5)
- Реакция: `422 unprocessable_entity`

---

## 5) API

### 5.1 Общее
- Base URL: `/api/v1`
- Формат ответа: JSON
- Пагинация: `limit` (default 20, max 100), `offset` (default 0)
- Аутентификация: JWT Bearer `Authorization: Bearer <token>`

### 5.2 Единый формат ошибок
```json
{
  "code": "post_not_found",
  "message": "Post not found",
  "details": {
    "post_id": "123"
  }
}