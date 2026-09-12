# Databases And Tables

We use PostgreSQL

## ID Service
 
* users
   * id: uuid, PK, default gen_random_uuid()
   * name: varchar(64)
   * picture: varchar(256), default null
   * role: enum('super_admin', 'normal'), default 'normal'
   * created_at: timestamptz now()

## Auth Service

* user_auth
   * id: uuid, PK, default gen_random_uuid()
   * user_id: uuid, FK
   * email: varchar(255), unique
   * password_hash: text not null

## Community Service
 
* communities
   * id: uuid, PK, default gen_random_uuid()
   * name: varchar(128)
   * slug: varchar(64), unique
   * description: TEXT
   * picture: varchar(255), default null
   * background_picture: varchar(255), default null
   * rules_path: varchar(255), null
   * status: enum('active', 'inactive')
   * visibility: enum('public', 'private')
   * access: enum('open', 'restricted', 'closed')
   * created_at: timestamptz now()

* tags
   * id: integer, PK, GENERATED ALWAYS AS IDENTITY
   * name: varchar(32), unique

* community_create_request_tags
   * request_id: uuid, FK
   * tag_id: integer, FK

* community_tags
   * community_id: uuid, FK
   * tag_id: integer, FK

* community_create_requests
   * id: uuid, PK, default gen_random_uuid()
   * rules_path: varchar(255), null
   * description: TEXT
   * user_id: uuid, FK
   * message: text
   * name: varchar(128)
   * picture: varchar(255), default null
   * background_picture: varchar(255), default null
   * status: enum('pending', 'approved', 'rejected')
   * access: enum('open', 'restricted', 'closed')
   * visibility: enum('public', 'private')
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
   * permission: jsonb  # this Array<String>

* community_join_requests
   * id: uuid, PK, default gen_random_uuid()
   * user_id: uuid, FK
   * community_id: uuid, FK
   * message: text
   * status: enum('pending', 'rejected', 'accepted')
   * reviewed_by: uuid, FK, null
   * reviewed_at: timestamptz, default null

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
   * title: varchar(200), not null
   * content: text, not null
   * attachments: jsonb, default null
   * pinned_until: timestamptz, null (<= end_at olmalı)
   * visibility: enum('all', 'community_page', 'member', 'moderator')
   * access: enum('all', 'member', 'moderator')
   * access_start_at: timestamptz, null
   * access_end_at: timestamptz, null
   * start_at: timestamptz
   * end_at: timestamptz, null
   * created_at:timestamptz, default now()

* event_participants
   * id: uuid, PK, default gen_random_uuid()
   * event_id: uuid, FK
   * user_id: uuid, FK
   * status: enum('requested', 'joined', 'no_show')
   * joined_at: timestampz, default now()


```mermaid
erDiagram
    %% ===== ID Service =====
    users {
        uuid id PK "default gen_random_uuid()"
        varchar(64) name
        varchar(256) picture "nullable"
        enum role "super_admin or normal, default 'normal'"
        timestamptz created_at "now()"
    }

    %% ===== Auth Service =====
    user_auth {
        uuid id PK "default gen_random_uuid()"
        uuid user_id FK
        varchar(255) email UK
        text password_hash "not null"
    }

    %% ===== Community Service =====
    communities {
        uuid id PK "default gen_random_uuid()"
        varchar(128) name
        varchar(64) slug UK
        text description
        varchar(255) picture "default null"
        varchar(255) background_picture "default null"
        varchar(255) rules_path "nullable"
        enum status "active or inactive"
        enum visibility "public or private"
        enum access "open, restricted or closed"
        timestamptz created_at "now()"
    }

    tags {
        integer id PK "GENERATED ALWAYS AS IDENTITY"
        varchar(32) name UK
    }

    community_create_request_tags {
        uuid request_id FK
        integer tag_id FK
    }

    community_tags {
        uuid community_id FK
        integer tag_id FK
    }

    community_create_requests {
        uuid id PK "default gen_random_uuid()"
        varchar(255) rules_path "nullable"
        text description
        uuid user_id FK
        text message
        varchar(128) name
        varchar(255) picture "default null"
        varchar(255) background_picture "default null"
        enum status "pending, approved or rejected"
        enum access "open, restricted or closed"
        enum visibility "public or private"
        uuid reviewed_by FK "nullable"
        timestamptz created_at "now()"
        timestamptz reviewed_at "nullable"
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
        timestamptz reviewed_at "default null"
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
        varchar(200) title "not null"
        text content "not null"
        jsonb attachments "default null"
        timestamptz pinned_until "nullable (<= end_at)"
        enum visibility "all, community_page, member or moderator"
        enum access "all, member or moderator"
        timestamptz access_start_at "nullable"
        timestamptz access_end_at "nullable"
        timestamptz start_at
        timestamptz end_at "nullable"
        timestamptz created_at "default now()"
    }

    event_participants {
        uuid id PK "default gen_random_uuid()"
        uuid event_id FK
        uuid user_id FK
        enum status "requested, joined or no_show"
        timestamptz joined_at "default now()"
    }

    %% ===== Relationships =====
    
    users ||--|| user_auth : "authenticates via"

    users ||--o{ community_create_requests : "submits (user_id)"
    users |o--o{ community_create_requests : "reviews (reviewed_by)"

    community_create_requests ||--o{ community_create_request_tags : "tagged with"
    tags ||--o{ community_create_request_tags : "used on request"

    communities ||--o{ community_tags : "tagged with"
    tags ||--o{ community_tags : "used on community"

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
```