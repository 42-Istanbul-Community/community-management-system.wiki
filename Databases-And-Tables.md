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
   * visibility: enum('all', 'member', 'moderator')
   * access: enum('all', 'member', 'moderator')
   * start_at: timestamptz
   * end_at: timestamptz, null
   * created_at:timestamptz, default now()

* event_participants
   * id: uuid, PK, default gen_random_uuid()
   * event_id: uuid, FK
   * user_id: uuid, FK
   * status: enum('requested', 'joined', 'no_show', 'rejected')
   * joined_at: timestampz, default now()
