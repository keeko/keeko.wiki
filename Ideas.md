## User / Account Management

Registration Modes:
- Instant login
- Account Activation first (via activation link send by mail)
- Options:
  - email field required (superseeded if account activation mode is on)
  - email verification link (see below)

User Modes:
- `is_blocked` -> user is blocked by admin and cannot login
- `is_activated` -> user hasn't activated himself -> request activation link

Emails:
- New model: `user_email` -> `id | user_id | mail | verified | is_primary`
  - Primary email is set as email property on user model (maybe via [`aggregate_column` Behavior](http://propelorm.org/documentation/behaviors/aggregate-column.html))