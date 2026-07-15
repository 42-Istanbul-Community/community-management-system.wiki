# Databases And Tables

The tables will be updated again based on the selected database software.

## ID Service

* users
   * id: uuid, PK
   * name: varchar(64)
   * image_path: varchar(255), null
   * email: varchar(255), unique
   * password_hash: varchar(255)
   * role: varchar(16) — 'superadmin' | 'normal', default 'normal'
* user_sessions
   * id: uuid, PK
   * user_id: uuid, FK
   * refresh_token: varchar(255), unique
   * expires_at: timestamp
   * revoked_at: timestamp, null

## Community Service

* communities
   * id: uuid, PK
   * name: varchar(128)
   * slug: varchar(64), unique
   * rules_path: varchar(255), null
   * status: varchar(16) — 'active' | 'inactive'
   * visibility: varchar(16) — 'public' | 'private'
   * access: varchar(16) — 'open' | 'request' | 'closed'
* tags
   * id: int, PK, auto-increment
   * name: varchar(32), unique
* community_tags
   * id: int, PK, auto-increment
   * community_id: uuid, FK
   * tag_id: int, FK
* community_create_requests
   * id: uuid, PK
   * rules_path: varchar(255), null
   * user_id: uuid, FK
   * message: text
   * name: varchar(128)
   * status: varchar(16) — 'pending' | 'rejected' | 'accepted'
   * reviewed_by: uuid, FK, null

## Membership Service

* community_members
   * id: uuid, PK
   * community_id: uuid, FK
   * user_id: uuid, FK
   * role: varchar(16) — 'member' | 'moderator' | 'admin'
   * joined_at: timestamp, default now
* moderator_permissions
   * id: uuid, PK
   * community_id: uuid, FK
   * permission: json
* community_join_requests
   * id: uuid, PK
   * user_id: uuid, FK
   * community_id: uuid, FK
   * message: text
   * status: varchar(16) — 'pending' | 'rejected' | 'accepted'
   * reviewed_by: uuid, FK, null

## Content Service

* announcements
   * id: uuid, PK
   * community_id: uuid, FK
   * author_id: uuid, FK
   * title: varchar(200)
   * content: text
   * pinned: boolean, default false
   * attachments: json, null
   * visibility: varchar(16) — 'all' | 'community_page' | 'member' | 'moderator'
   * created_at: timestamp, default now
* events
   * id: uuid, PK
   * community_id: uuid, FK
   * author_id: uuid, FK
   * capacity: int, null
   * pinned_until: timestamp, null (<= end_at olmalı)
   * visibility: varchar(16) — 'all' | 'community_page' | 'member' | 'moderator'
   * access: varchar(16) — 'all' | 'member' | 'moderator'
   * access_start_at: timestamp, null
   * access_end_at: timestamp, null
   * start_at: timestamp
   * end_at: timestamp, null
* event_participants
   * id: uuid, PK
   * event_id: uuid, FK
   * user_id: uuid, FK
   * status: varchar(16) — 'requested' | 'joined' | 'no_show'

## Notification Service

* notifications
   * id: uuid, PK
   * user_id: uuid, FK
   * type: varchar(64) — örn. 'application.accepted'
   * title: varchar(200)
   * message: text
   * read_at: timestamp, null

## Log Service

* admin_logs
   * id: int, PK, auto-increment
   * actor_id: uuid
   * action: varchar(64)
   * target_type: varchar(32)
   * target_id: uuid
   * meta: json