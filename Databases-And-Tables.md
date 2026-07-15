# Databases And Tables

We use PostgreSQL

## ID Service
 
* users
   * id: uuid, PK, default gen_random_uuid()
   * name: varchar(64)
   * image_path: varchar(255), null
   * email: varchar(255), unique
   * password_hash: varchar(255)
   * role: enum('superadmin', 'normal'), default 'normal'
* user_sessions
   * id: uuid, PK, default gen_random_uuid()
   * user_id: uuid, FK
   * refresh_token: varchar(255), unique
   * expires_at: timestamptz
   * revoked_at: timestamptz, null
## Community Service
 
* communities
   * id: uuid, PK, default gen_random_uuid()
   * name: varchar(128)
   * slug: varchar(64), unique
   * rules_path: varchar(255), null
   * status: enum('active', 'inactive')
   * visibility: enum('public', 'private')
   * access: enum('open', 'request', 'closed')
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
   * user_id: uuid, FK
   * message: text
   * name: varchar(128)
   * status: enum('pending', 'rejected', 'accepted')
   * reviewed_by: uuid, FK, null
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