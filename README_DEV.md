# Testing Branch Overview
This branch tracks active development work that has not yet been merged into production. Use this branch to follow ongoing changes and review the current development status.

## Current Goals / Scope

### V0.5 - Status States & Profile Customization
- Open and Closed are not enough
  - Paused/Postponed
  - Canceled
  - maybe others
- User Profile
  - add custom 'upcoming' timeline. currently hardcoded to 72 hours from due date.
  - Date format
    - MM/DD/YYYY
    - DD/MM/YYYY
    - YYYY-MM-DD
  - Time format
    - 12-hour
    - 24-hour
  - Week start day
    - Sunday
    - Monday
    - ect...

### V0.6 - Notifications
- User-defined notifications, including but not limited to:
  - add methods of being notifed
  - pair methods with content type
- What to notify on
  - When a work order is created or submitted
  - When a work order is edited
  - When a work order is completed
  - When a work order is reopened or reactivated
- How to notify
  - Internal status page
  - Email
  - Other notification methods, such as:
    - Text message
    - Push notification service, such as Pushover
  - Notificaiton timing
    - at time of due
    - 1 hour before
    - 1 day before
    - when created

## Active Focus
- 

## Completed Work
- 

## Known Issues
- 

## Next Steps
- 

## Notes
- proposed solution - Further feature expansion can make submitter and fulfiller roles too broad of roles
  - add new table that provides user groups/teams. each group/team can then have individualized submitter/fulfiller rights.
