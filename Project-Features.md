# Project Features

## URI Map

### Public

Accessible without an account.

```
• /                        - Landing page. (Product intro, featured communities, FAQ.)
• /communities             - Community list with search, filters and sorting.
• /communities/:slug       - Community details. (Panels vary by role.)
• /login
• /register
• /privacy                 - Privacy Policy. (Required by the subject.)
• /terms                   - Terms of Service. (Required by the subject.)
• *                        - 404 Not Found.
```

### Community Members Only

Requires membership in the community identified by `:slug`.

```
• /communities/:slug/announcements
• /communities/:slug/announcements/:id
• /communities/:slug/events
• /communities/:slug/events/:id
• /communities/:slug/members
• /communities/:slug/applications    - Moderator and above.
• /communities/:slug/settings        - Admin only.
```

### User Only

Requires an authenticated session.

```
• /me                      - Profile. Display name and avatar are set here.
• /me/requests             - Join and community creation requests, with status.
• /me/communities/new      - Community creation request form.
```

### SuperAdmin

```
• /superadmin
• /superadmin/community-requests
• /superadmin/users
```

---

## Implementation Status

| Route | Status |
| --- | --- |
| `/` | Done |
| `/communities` | Done (static data) |
| `/login` | Form and validation done, not wired to the API |
| `/register` | Form and validation done, not wired to the API |
| `/privacy` | Not started |
| `/terms` | Not started |
| `*` | Done |
| Everything else | Not started |

---

## Features

- Communities log. (All events will be logged.)
- SuperAdmin log. (All events will be logged.)
- (!)YELLOW: Weekly log.

---

## Roles and Permissions

### Main Roles

#### User

- Default role.
- Join request to any community.
- Community create request to SuperAdmin.

#### SuperAdmin

- Top level role.
- Supervision over all communities. (Create, edit, remove communities, accept or decline community requests, assign community admin or moderator.)
- All permissions on Community Admins.

### Community Roles

#### Community Member

- Default member role.
- See announcements and events.
- Join any event.

#### Community Moderator

- User moderation. (Accept or decline applications.)
- Member moderation. (Kick or block a member within the community.)

#### Community Admin

- Community moderation. (Assign moderators, edit moderator permissions, accept or close applications.)

---

## Notes

- Registration only collects email, password and a display name. Avatar is optional at signup and can be changed later on `/me`.
- `/privacy` and `/terms` must contain real content. The subject rejects the project if these pages are missing or left as placeholders.
