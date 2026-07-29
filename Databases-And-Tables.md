# Databases And Tables

We use PostgreSQL

## ID Service
 
* users
   * id: uuid, PK, default gen_random_uuid()
   * name: varchar(64)
   * picture: varchar(255), default null
   * role: enum('superadmin', 'normal'), default 'normal'
   * created_at: timestamptz now()

## Auth Service

* user_auth
   * id: uuid, PK, default gen_random_uuid()
   * user_id: uuid, FK
   * email: varchar(255), unique
   * password_hash: varchar(255)

* user_sessions
   * id: uuid, PK, default gen_random_uuid()
   * user_id: uuid, FK
   * session_token: varchar(255), unique
   * refresh_token: varchar(255), unique
   * expires_at: timestamptz
   * revoked_at: timestamptz, null
   * created_at: timestamptz now()

## Community Service
 
* communities
   * id: uuid, PK, default gen_random_uuid()
   * name: varchar(128)
   * slug: varchar(64), unique
   * description: TEXT
   * rules_path: varchar(255), null
   * status: enum('active', 'inactive')
   * visibility: enum('public', 'private')
   * access: enum('open', 'restricted', 'closed')
   * created_at: timestamptz now()

* tags
   * id: integer, PK, GENERATED ALWAYS AS IDENTITY
   * name: varchar(32), unique

* community_tags
   * id: integer, PK, GENERATED ALWAYS AS IDENTITY
   * community_id: uuid, FK
   * tag_id: integer, FK

* community_create_requests
   * id: uuid, PK, default gen_random_uuid()
   * rules_path: varchar(255), null
   * description: TEXT
   * user_id: uuid, FK
   * message: text
   * name: varchar(128)
   * status: enum('pending', 'approved', 'rejected')
   * reviewed_by: uuid, FK, null
   * created_at: timestamptz now()
   * reviewed_at:  timestamptz, null

## Membership Service
 
* community_members
   * id: uuid, PK, default gen_random_uuid()
   * community_id: uuid, FK
   * user_id: uuid, FK
   * role: enum('member', 'moderator', 'admin')
   * joined_at: timestamptz, default now()
* moderator_permissions
   * id: uuid, PK, default gen_random_uuid()
   * community_id: uuid, FK
   * permission: jsonb
* community_join_requests
   * id: uuid, PK, default gen_random_uuid()
   * user_id: uuid, FK
   * community_id: uuid, FK
   * message: text
   * status: enum('pending', 'rejected', 'accepted')
   * reviewed_by: uuid, FK, null
## Content Service
 
* announcements
   * id: uuid, PK, default gen_random_uuid()
   * community_id: uuid, FK
   * author_id: uuid, FK
   * title: varchar(200)
   * content: text
   * pinned: boolean, default false
   * attachments: jsonb, null
   * visibility: enum('all', 'community_page', 'member', 'moderator')
   * created_at: timestamptz, default now()
* events
   * id: uuid, PK, default gen_random_uuid()
   * community_id: uuid, FK
   * author_id: uuid, FK
   * capacity: integer, null
   * pinned_until: timestamptz, null (<= end_at olmalı)
   * visibility: enum('all', 'community_page', 'member', 'moderator')
   * access: enum('all', 'member', 'moderator')
   * access_start_at: timestamptz, null
   * access_end_at: timestamptz, null
   * start_at: timestamptz
   * end_at: timestamptz, null
* event_participants
   * id: uuid, PK, default gen_random_uuid()
   * event_id: uuid, FK
   * user_id: uuid, FK
   * status: enum('requested', 'joined', 'no_show')
## Notification Service
 
* notifications
   * id: uuid, PK, default gen_random_uuid()
   * user_id: uuid, FK
   * type: varchar(64) — örn. 'application.accepted'
   * title: varchar(200)
   * message: text
   * read_at: timestamptz, null
## Log Service
 
* admin_logs
   * id: integer, PK, GENERATED ALWAYS AS IDENTITY
   * actor_id: uuid
   * action: varchar(64)
   * target_type: varchar(32)
   * target_id: uuid
   * meta: jsonb


```mermaid
erDiagram
    %% ===== ID Service =====
    users {
        uuid id PK "default gen_random_uuid()"
        varchar(64) name
        varchar(255) image_path "nullable"
        varchar(255) email UK
        varchar(255) password_hash
        enum role "superadmin or normal, default normal"
    }

    user_sessions {
        uuid id PK "default gen_random_uuid()"
        uuid user_id FK
        varchar(255) refresh_token UK
        timestamptz expires_at
        timestamptz revoked_at "nullable"
    }

    %% ===== Community Service =====
    communities {
        uuid id PK "default gen_random_uuid()"
        varchar(128) name
        varchar(64) slug UK
        varchar(255) rules_path "nullable"
        enum status "active or inactive"
        enum visibility "public or private"
        enum access "open, request or closed"
    }

    tags {
        integer id PK "GENERATED ALWAYS AS IDENTITY"
        varchar(32) name UK
    }

    community_tags {
        integer id PK "GENERATED ALWAYS AS IDENTITY"
        uuid community_id FK
        integer tag_id FK
    }

    community_create_requests {
        uuid id PK "default gen_random_uuid()"
        varchar(255) rules_path "nullable"
        uuid user_id FK
        text message
        varchar(128) name
        enum status "pending, rejected or accepted"
        uuid reviewed_by FK "nullable"
    }

    %% ===== Membership Service =====
    community_members {
        uuid id PK "default gen_random_uuid()"
        uuid community_id FK
        uuid user_id FK
        enum role "member, moderator or admin"
        timestamptz joined_at "default now()"
    }

    moderator_permissions {
        uuid id PK "default gen_random_uuid()"
        uuid community_id FK
        jsonb permission
    }

    community_join_requests {
        uuid id PK "default gen_random_uuid()"
        uuid user_id FK
        uuid community_id FK
        text message
        enum status "pending, rejected or accepted"
        uuid reviewed_by FK "nullable"
    }

    %% ===== Content Service =====
    announcements {
        uuid id PK "default gen_random_uuid()"
        uuid community_id FK
        uuid author_id FK
        varchar(200) title
        text content
        boolean pinned "default false"
        jsonb attachments "nullable"
        enum visibility "all, community_page, member or moderator"
        timestamptz created_at "default now()"
    }

    events {
        uuid id PK "default gen_random_uuid()"
        uuid community_id FK
        uuid author_id FK
        integer capacity "nullable"
        timestamptz pinned_until "nullable, must be <= end_at"
        enum visibility "all, community_page, member or moderator"
        enum access "all, member or moderator"
        timestamptz access_start_at "nullable"
        timestamptz access_end_at "nullable"
        timestamptz start_at
        timestamptz end_at "nullable"
    }

    event_participants {
        uuid id PK "default gen_random_uuid()"
        uuid event_id FK
        uuid user_id FK
        enum status "requested, joined or no_show"
    }

    %% ===== Notification Service =====
    notifications {
        uuid id PK "default gen_random_uuid()"
        uuid user_id FK
        varchar(64) type "e.g. application.accepted"
        varchar(200) title
        text message
        timestamptz read_at "nullable"
    }

    %% ===== Log Service =====
    admin_logs {
        integer id PK "GENERATED ALWAYS AS IDENTITY"
        uuid actor_id
        varchar(64) action
        varchar(32) target_type "polymorphic type discriminator"
        uuid target_id "polymorphic, points to table named by target_type"
        jsonb meta
    }

    %% ===== Relationships =====
    users ||--o{ user_sessions : "owns"

    users ||--o{ community_create_requests : "submits (user_id)"
    users |o--o{ community_create_requests : "reviews (reviewed_by)"

    communities ||--o{ community_tags : "tagged with"
    tags ||--o{ community_tags : "used on"

    communities ||--o{ community_members : "has"
    users ||--o{ community_members : "belongs to"

    communities ||--o{ moderator_permissions : "defines"

    users ||--o{ community_join_requests : "submits (user_id)"
    communities ||--o{ community_join_requests : "receives"
    users |o--o{ community_join_requests : "reviews (reviewed_by)"

    communities ||--o{ announcements : "posts"
    users ||--o{ announcements : "authors (author_id)"

    communities ||--o{ events : "hosts"
    users ||--o{ events : "authors (author_id)"

    events ||--o{ event_participants : "has"
    users ||--o{ event_participants : "joins"

    users ||--o{ notifications : "receives"

    users |o--o{ admin_logs : "performs (actor_id)"
```