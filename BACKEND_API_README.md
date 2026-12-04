# METS Admin Console Backend Handoff

These routes are the proposed core API for this dashboard. They are not implemented backend APIs.

## Proposed endpoints

Base path: `/api/v1`

### Authentication and profile

| Method | Endpoint |
|---|---|
| POST | `/auth/login` |
| POST | `/auth/logout` |
| GET | `/auth/me` |

### Dashboard

| Method | Endpoint |
|---|---|
| GET | `/dashboard` |

### Employees

| Method | Endpoint |
|---|---|
| GET | `/employees` |
| POST | `/employees` |
| PATCH | `/employees/{employeeId}` |

### Teams

| Method | Endpoint |
|---|---|
| GET | `/teams` |
| POST | `/teams` |
| PATCH | `/teams/{teamId}` |

### Attendance and leave

| Method | Endpoint |
|---|---|
| GET | `/attendance` |
| POST | `/attendance/actions` |

### Live tracking

| Method | Endpoint |
|---|---|
| GET | `/tracking/live` |

### Field visits

| Method | Endpoint |
|---|---|
| GET | `/visits` |
| POST | `/visits/{visitId}/decision` |

### Targets and performance

| Method | Endpoint |
|---|---|
| GET | `/performance` |
| POST | `/targets` |

### Payroll

| Method | Endpoint |
|---|---|
| GET | `/payroll/batches` |
| POST | `/payroll/batches/{batchId}/actions` |

### Reports

| Method | Endpoint |
|---|---|
| POST | `/reports` |
| GET | `/reports/{reportId}` |

### Notifications

| Method | Endpoint |
|---|---|
| GET | `/notifications` |
| PATCH | `/notifications` |

### Audit and settings

| Method | Endpoint |
|---|---|
| GET | `/audit-logs` |
| GET | `/settings` |
| PATCH | `/settings` |

## Questions for the backend and product teams

1. Which login method and session approach should the dashboard use? Is multi-factor authentication required?
2. What roles and permissions are required, and which data can each role access?
3. Is the system multi-organization, and how is organization access determined for each request?
4. Which employee fields are required? Who creates employee IDs, and what fields must be unique?
5. Can a team be created without a Team Lead? Are territories and schedules managed records or text fields?
6. What are the attendance, timezone, shift, correction, and leave-approval rules?
7. Which service handles face verification, and what consent, exception, retention, and deletion rules apply?
8. When may location tracking run? What update interval, retention period, and access rules apply to location history?
9. What visit evidence and approval decisions are required? Which decisions require a reason?
10. Which metrics and rules determine target achievement and performance results?
11. What payroll calendar, currency, calculation, approval, adjustment, and payment rules apply?
12. Which report formats, notification channels, pagination rules, and audit retention periods are required?
