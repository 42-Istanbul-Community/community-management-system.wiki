## URI Map

```
• / - Index page. (Community list, applications, community create request etc.)
• /login
• /register
• /communities - (Community list with filter.)
• /communities/:slug - (Community details with diffrent pannels for role.)
• /communities/:slug/application-form
```
### Community Members Only
```
• /communities/:slug/announcements
• /communities/:slug/announcements/:id
• /communities/:slug/events
• /communities/:slug/events/:id
• /communities/:slug/members
• /communities/:slug/applications
• /communities/:slug/settings
```
### User Only
```
• /me
• /me/requests
• /me/communities/new
```
### SuperAdmin
```
• /superadmin
• /superadmin/community-requests
• /superadmin/users
```

## Features
- Communities log. (All events will be logged.)
- SuperAdmin log. (All events will be logged.)
- (!)YELLOW: Weekly log. 

## Roles and Permissions

### Main Roles
#### User
- Default role.
- Join request to any community
- Community create request to SuperAdmin
#### SuperAdmin
- Top level role.
- Supervision to all communities. (Create, edit, remove communities, accept/decline community requests, assign community admin or moderator)
- All permissions on Community Admins
***

### Community Roles
#### Community Member
- Default member role.
- See announces and events.
- Join any event.
#### Community Moderator
- User moderation. (Accept/decline users application)
- Community Member moderation. (Kick or block community member on community)
#### Community Admin
- Community moderation. (Assign community moderators, edit community moderator permissions, accept or close applications on community)