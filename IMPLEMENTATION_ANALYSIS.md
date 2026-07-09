# Implementation Analysis

## Project Overview

This repository contains four connected applications:

1. **CRM Backend** - `vsoft-spilit-backup/backend`
   - Express.js API using PostgreSQL through `pg`.
   - Manages CRM employees, leads, customers, subscription plans, tasks, tickets, departments, notifications, CRM-to-ERP integration, follow-up reminders, and paid subscription expiry lifecycle.

2. **CRM Frontend** - `vsoft-spilit-backup/Vconstech`
   - React/Vite CRM dashboard.
   - Provides login, dashboard, lead management, customer management, subscription plan management, team member management, department workspaces, task/ticket pages, and invitation registration screens.

3. **ERP Backend** - `Server_codes/Vconstech_backend`
   - Express.js API using Prisma with PostgreSQL.
   - Manages ERP users, companies, projects, engineers, materials, material requests, usage logs, clients, billing, contracts, labour, financial records, CRM invitations, registrations, subscription sync, Razorpay webhooks, and payment notifications.

4. **ERP Frontend** - `Server_codes/Vconstech_frontend`
   - React/Vite ERP application.
   - Provides admin ERP dashboards, project/material/financial/contract/file/billing/labour views, engineer login/workspaces, and super admin user management.

5. **Public Website** - `Vconstech-site-master`
   - React/Vite public site.
   - Provides marketing pages, contact/free trial forms, invitation registration, pricing page, Razorpay payment checkout, payment result page, CRM plan synchronization, and ERP purchase activation calls.

Static image/video assets and upload folders are content storage. They do not define business behavior except where upload controllers store or serve file paths.

## System Architecture

The architecture is a split CRM/ERP/web stack:

- CRM owns lead, customer, plan, follow-up, task, ticket, and sales lifecycle data.
- ERP owns ERP account login, construction project execution data, company-scoped operational data, trial state, subscription activation state, and ERP account status.
- Public website displays CRM-managed pricing plans and forwards pricing purchases to ERP subscription sync.
- CRM and ERP communicate through API-key protected integration endpoints.
- Razorpay checkout runs from the public website, while ERP backend contains a Razorpay webhook route for server-side payment notification handling.
- Email is sent from CRM backend through Nodemailer utilities, from ERP backend through `src/utils/mailer.js`, and from the public website through EmailJS for contact/free-trial forms.

## Folder Structure

### Repository Root

- `Server_codes/README.md` - high-level server code documentation placeholder.
- `Server_codes/Vconstech_backend` - ERP backend.
- `Server_codes/Vconstech_frontend` - ERP frontend.
- `Vconstech-site-master` - public website.
- `vsoft-spilit-backup/backend` - CRM backend.
- `vsoft-spilit-backup/Vconstech` - CRM frontend.

### CRM Backend

- `server.js` - Express bootstrap, route mounting, schema bootstrap, cron startup.
- `config/` - PostgreSQL, email, and multer configuration.
- `controllers/` - request handlers for CRM modules.
- `routes/` - Express route declarations.
- `services/` - CRM business services.
- `integration/` - ERP integration controllers, routes, middleware, clients, and workflow services.
- `database/` - non-destructive schema merge SQL and startup schema helper.
- `scripts/` - standalone scheduler scripts and verification scripts.
- `utils/` - email, validation, and notification helpers.

### ERP Backend

- `server.js` - Express bootstrap, raw webhook route mounting, JSON middleware, API routes, health endpoint, startup logging.
- `prisma/schema.prisma` - ERP database model source.
- `prisma/migrations/` - active Prisma migrations.
- `prisma/migrations_backup/` - older migration history snapshots.
- `src/config/` - Prisma client and upload configuration.
- `src/controllers/` - API handlers for ERP modules.
- `src/routes/` - route declarations.
- `src/services/` - subscription sync, CRM integration, invitations, labour services.
- `src/middlewares/` - JWT auth, API key auth, project access middleware.
- `src/utils/` - mailer, password generation, IDs, invitation validation.
- `uploads/` - uploaded ERP files served by Express.

### Public Website

- `src/App.jsx` - route tree.
- `src/pages/` - website pages including pricing, payment result, invitation registration, contact, home, about, blog, support, project management.
- `src/components/` - header, footer, scroll, floating buttons.
- `src/config/emailjs.js` - EmailJS environment/default configuration.
- `src/assets/` - images and videos used by website pages.

### CRM Frontend

- `src/App.jsx` - CRM route tree and protected route wrapper.
- `src/components/` - CRM UI modules for auth, leads, customers, subscriptions, team members, departments, layout, tickets, employee workspace.
- `src/Pages/` - page-level CRM views.
- `src/config/api.js` - frontend API base configuration.
- `src/data/` - local display data and constants used by dashboard/workspace components.
- `src/utils/` - validation and subscription helpers.

### ERP Frontend

- `src/App.jsx` - ERP route tree.
- `src/api/` - frontend API clients for projects, materials, labour, financials, contracts, engineers, cost calculation.
- `src/components/` - common UI, login, material management, employee modules, super admin dashboard, profile, site engineer modals.
- `src/pages/` - admin, employee, super admin, interiors, and billing pages.
- `src/hooks/` - dashboard and billing state hooks.
- `src/services/` - report service.

## System Data Stores

### CRM Database

The CRM backend uses PostgreSQL directly through `pg` in `vsoft-spilit-backup/backend/config/database.js`.

Observed CRM tables from SQL/controller usage:

- `team_members` - CRM employees, credentials, departments, reset tokens.
- `leads` - sales leads with status, contact data, plan, requirements, assignment, follow-up date/time, reminder flags, and conversion marker.
- `customers` - CRM customers with lead reference, contact data, plan, payment/subscription state, ERP references, trial dates, subscription dates, reminder fields.
- `subscription_history` - audit history for customer subscription actions such as `NEW`, `PLAN_CHANGED`, `ACTIVATED`, `DEACTIVATED`, `RENEWED`, `EXPIRED`.
- `plans` - CRM subscription plan records.
- `plan_features` - plan feature rows linked to `plans.id`.
- `tasks` - assigned CRM tasks, department/status/updated metadata.
- `task_updates` - employee work notes for tasks.
- `tickets` - CRM support/workspace tickets with ticket number, type, state, urgency, department, assignee, caller, due date, and descriptions.
- `ticket_number_counters` - per-ticket-type counters for incident/request ticket numbers.
- `ticket_history` - ticket status/worknote/follow-up history.
- `notifications` - CRM employee notifications.
- `crm_erp_customer_mappings` - CRM-to-ERP invitation/customer mapping and idempotency state.
- `crm_erp_status_events` - idempotent CRM events for ERP status sync, renewal reminders, and subscription expiry processing.

`database/ensureSchema.js` runs at CRM startup and applies non-destructive `ALTER TABLE`, `CREATE TABLE IF NOT EXISTS`, and `CREATE INDEX IF NOT EXISTS` statements.

### ERP Database

The ERP backend uses Prisma and PostgreSQL through `Server_codes/Vconstech_backend/prisma/schema.prisma`.

Primary ERP models:

- `User` - ERP login user. Stores name, unique email, bcrypt password, role, company, client link, CRM IDs, ERP customer ID, active flag, account status, subscription status, plan, trial dates, subscription activation date.
- `Company` - tenant/company record. Owns users, engineers, projects, clients, materials, labour, bills, CRM invitations.
- `Client` - ERP customer/client entity connected to company and used by CRM invitation/direct pricing purchase flows.
- `CrmInvitation` - CRM invitation record with idempotency key, CRM lead/customer IDs, ERP customer ID, status, company/client link, registered user, request payload.
- `CustomerSubscription` - ERP subscription event log and CRM sync state for trial/subscription lifecycle.
- `Project` - construction project with company, client, engineer, budget, dates, status, progress, files, finances, materials, contracts, daily progress.
- `Engineer` - site engineer employee login/profile record.
- `ProjectAssignment` - many-to-many project/user assignment.
- `Material`, `ProjectMaterial`, `MaterialUsage`, `MaterialRequest` - material catalog, assignment, usage, and request workflows.
- `Notification` - ERP engineer/admin notifications.
- `Contract` - project contract records.
- `FinancialTransaction` and `ProjectExpense` - project financial records.
- `File` - uploaded project file metadata.
- `Labour` and `LabourPayment` - labour records and payments.
- `daily_progress_updates` - engineer progress updates.
- `Bill` and `BillItem` - billing/invoice records.
- `PaymentNotification` - Razorpay/payment activity shown to super admin.

## Authentication Flow

### CRM Authentication

Implementation files:

- `vsoft-spilit-backup/backend/controllers/authController.js`
- `vsoft-spilit-backup/backend/routes/authRoutes.js`
- `vsoft-spilit-backup/Vconstech/src/components/Authentication/Login.jsx`
- `ForgotPassword.jsx`, `ResetPassword.jsx`

Workflow:

1. CRM login posts `email`, `password`, and `department` to `POST /api/auth/login`.
2. Backend fetches `team_members` by email.
3. Department is compared case-insensitively with the selected department.
4. Password is compared with `bcryptjs.compare`.
5. Response returns the employee without password/reset token fields.
6. CRM frontend stores the employee in `localStorage`.
7. `ProtectedRoute` in CRM frontend checks `localStorage.getItem("employee")`.

Password reset:

1. `POST /api/auth/forgot-password` finds a team member by email.
2. A 32-byte hex token is generated using Node `crypto`.
3. Token and 15-minute expiry are stored in `team_members`.
4. `sendPasswordResetEmail` sends a reset link.
5. `POST /api/auth/reset-password/:token` verifies token and expiry, hashes the new password with bcrypt, clears reset token fields.
6. `POST /api/auth/change-password` requires employee ID, old password, and new password of at least 8 characters.

### ERP Authentication

Implementation files:

- `Server_codes/Vconstech_backend/src/routes/authRoute.js`
- `Server_codes/Vconstech_backend/src/routes/engineerRoute.js`
- `Server_codes/Vconstech_backend/src/middlewares/authMiddlewares.js`
- `Server_codes/Vconstech_frontend/src/components/Login.jsx`
- `Server_codes/Vconstech_frontend/src/components/Employee/EmployeeLogin.jsx`

Admin/user login:

1. `POST /api/auth/login` accepts email and password.
2. Backend finds `User` by unique email and includes company name.
3. Login is blocked if `user.isActive` is false.
4. Password is validated with bcrypt.
5. JWT is signed with `JWT_SECRET`, containing `userId`, `email`, `role`, and `companyId`, expiring in 7 days.
6. Response includes token and safe user fields.

Admin/user signup:

1. `POST /api/auth/signup` validates name/email/password.
2. Rejects duplicate `User.email`.
3. Validates role as `Admin` or `Site_Engineer`.
4. Finds or creates company by `companyName`.
5. Hashes password and creates user.
6. Returns JWT.

JWT middleware:

- `authenticateToken` reads `Authorization: Bearer`.
- For engineer tokens where `decoded.type === "engineer"`, it skips ERP `User.isActive` lookup.
- For admin/user tokens, it re-checks `User.isActive` on every request.
- `authorizeRole(...roles)` compares token role after uppercase normalization.

## User Roles

### CRM Roles

CRM roles are stored on `team_members` and used through department/workspace pages. The backend validates department during login and uses team member assignment IDs/employee IDs in leads, tasks, tickets, and notifications.

Observed CRM role/department surfaces:

- Sales
- Support
- Technical
- Marketing
- Team/admin-style dashboard users

### ERP Roles

ERP backend uses:

- `Admin` - company admin, can create/update protected ERP resources where routes require `authorizeRole('Admin')`.
- `Site_Engineer` - engineer-related access; engineer login creates JWTs with `type: "engineer"`.
- Super admin - implemented as separate frontend pages and routes under `/api/superadmin`, with its own login/create-user/user-management behavior.

## API Endpoints

### CRM Backend Routes

Base server: `vsoft-spilit-backup/backend/server.js`.

| Base Path | Route File | Purpose |
|---|---|---|
| `/api/auth` | `routes/authRoutes.js` | CRM employee login and password management |
| `/api/team` | `routes/teamRoutes.js` | Team member CRUD, roles, departments |
| `/api/leads` | `routes/leadRoutes.js` | Lead CRUD, work history, updates, lead conversion |
| `/api/customers` | `routes/customerRoutes.js` | Customer CRUD, renewal, reminders, subscription history |
| `/api/tasks` | `routes/taskRoutes.js` | Task CRUD, status updates, work updates |
| `/api/plans` | `routes/planRoutes.js` | Subscription plan read/update |
| `/api/tickets` | `routes/ticketRoutes.js` | Ticket CRUD, assignment, status, history, stats |
| `/api/notifications` | `routes/notificationRoutes.js` | CRM notifications |
| `/api/dashboard` | `routes/dashboardRoutes.js` | CRM dashboard stats |
| `/api/departments` | `routes/departmentRoutes.js` | Department dashboards, members, health, performance |
| `/api/integration` | `integration/routes/integrationRoutes.js` | CRM-ERP integration endpoints |

Key CRM endpoint behavior:

- `POST /api/leads/:id/convert-to-customer` converts a lead, creates or reuses the linked customer, writes subscription history, marks the lead, and triggers ERP invitation.
- `GET /api/plans` returns plans with nested `features`.
- `PUT /api/plans/:id` updates plan core fields and replaces plan features.
- `POST /api/integration/customers/direct-pricing-purchase` creates/reuses a CRM customer for direct website purchase through `handleDirectPricingPurchase`.
- `POST /api/integration/customer-status-events` receives ERP status changes and syncs CRM state.
- `GET /api/integration/registration/invitations/:invitationId` exposes CRM invitation data for registration.

### ERP Backend Routes

Base server: `Server_codes/Vconstech_backend/server.js`.

| Base Path | Route File | Purpose |
|---|---|---|
| `/webhook` | `src/routes/webhookRoute.js` | Razorpay webhook |
| `/api/auth` | `src/routes/authRoute.js` | ERP signup/login/company list |
| `/api/invitations` | `src/routes/invitationRoutes.js` | CRM invitation creation |
| `/api/registration` | `src/routes/registrationRoutes.js` | Invitation validation and registration |
| `/api/subscription-sync` | `src/routes/subscriptionSyncRoutes.js` | Trial, purchase activation, pricing customer lookup, status sync |
| `/api/payment-notifications` | `src/routes/paymentNotificationRoute.js` | Payment notification list/read |
| `/api/superadmin` | `src/routes/superadminRoute.js` | Super admin create/update/delete/export users |
| `/api/projects` | `src/routes/projectRoute.js` | Project CRUD, progress, files |
| `/api/engineers` | `src/routes/engineerRoute.js` | Engineer login/profile/project access |
| `/api/users` | `src/routes/userRoute.js` | ERP user profile, password, logo, employees |
| `/api/clients` | `src/routes/ClientRoutes.js` | Client CRUD |
| `/api/materials` | `src/routes/materialRoutes.js` | Material dashboard, CRUD, stats |
| `/api/project-materials` | `src/routes/projectMaterialRoutes.js` | Project material assignment |
| `/api/material-requests` | `src/routes/materialRequestRoutes.js` | Employee material requests and admin approval |
| `/api/usage-logs` | `src/routes/usageLogRoutes.js` | Material usage logs |
| `/api/notifications` | `src/routes/notificationRoutes.js` | ERP notifications |
| `/api/financial` | `src/routes/financialRoutes.js` | Financial project records and summary |
| `/api/contracts` | `src/routes/contractRoutes.js` | Contract CRUD |
| `/api/labours` | `src/routes/labourRoutes.js` | Labour CRUD, upload, payments |
| `/api/bills` | `src/routes/billingRoutes.js` | Bill CRUD and status |
| `/api/reports` | `src/routes/reportRoutes.js` | PDF usage report |
| `/api/daily-progress` | `src/routes/dailyProgressRoutes.js` | Engineer daily progress updates |
| `/api/test` | `src/routes/test.js` | DB test |

## Request/Response Patterns

CRM responses usually use one of these shapes:

- Success object: `{ success: true, ... }`
- Raw array for list endpoints such as `GET /api/leads`, `GET /api/customers`, `GET /api/plans`
- Validation errors: `{ success: false, message: "Please fix the highlighted fields.", errors: {...} }`
- Conflict duplicates for leads/customers with field-specific flags or errors
- Server errors: `{ success: false, message: err.message }` or `{ error: err.message }`

ERP responses usually use:

- `{ success: true, data }` for subscription sync and integration style endpoints.
- `{ message, token, user }` for auth.
- `{ success: false, error, details }` for service errors.
- Module-specific shapes such as `{ projects, count }`, `{ material }`, `{ bills }`, or `{ notifications }`.

## CRM Modules

### Auth Module

Purpose:

- Authenticates CRM employees by email, password, and department.
- Handles forgot/reset/change password.

Technical implementation:

- Uses `bcryptjs` for password comparison and hashing.
- Uses `crypto.randomBytes(32)` for reset tokens.
- Does not issue JWTs; frontend uses localStorage employee state.

Database operations:

- Reads and updates `team_members`.

Validation:

- Login requires email, password, department.
- Change password requires new password length of at least 8.
- Reset token must exist and not be expired.

Error handling:

- 400 for missing data.
- 401 for invalid credentials or department mismatch.
- 404 for unknown reset email.
- 500 for unexpected errors.

### Lead Module

Purpose:

- Creates, lists, updates, deletes, and converts sales leads.
- Supports follow-up reminder metadata.

Technical implementation:

- `controllers/leadController.js` validates lead payload, normalizes phone/email/text, and prevents editing converted leads.
- `routes/leadRoutes.js` exposes CRUD plus work-history/update routes.
- Lead conversion is delegated to `subscriptionController.convertLeadToCustomer`.

Database operations:

- CRUD on `leads`.
- Duplicate lookup by lowercase email or normalized phone.
- Conversion checks `customers.lead_id`.

Business rules:

- Lead date cannot be in the future.
- Plan is required unless status is `new`.
- Converted leads cannot be edited.
- Duplicate email/phone is rejected.

Validation:

- Name minimum 3 characters.
- Indian mobile number pattern `[6-9]\d{9}`.
- Valid email regex.
- Requirements minimum 10 characters when provided.

Error handling:

- 400 validation errors.
- 409 duplicate or converted lead update.
- 404 not found.
- 500 unexpected errors.

### Lead Work History Module

Purpose:

- Records work history and updates for leads.

Implementation:

- Exposed through `routes/leadRoutes.js` with `leadWorkHistoryController`.
- Uses dedicated controller methods for create/get work history and create/get updates.

Database operations:

- Reads/writes lead work history/update tables used by the CRM workspace.

### Customer Module

Purpose:

- Manages CRM customers, subscription dates, renewals, reminders, status, and duplicate prevention.

Technical implementation:

- `controllers/customerController.js` uses `services/customerService.js` for validation, duplicate detection, and record creation.
- `services/subscriptionDateService.js` calculates plan duration dates and resolves plan data.
- `sendSubscriptionReminderEmail` sends manual reminders.

Database operations:

- CRUD on `customers`.
- Writes `subscription_history`.
- Reads `plans` for price/duration mapping.

Business rules:

- Customer duplicates are checked by normalized email and phone.
- Plan changes recalculate subscription dates and create `PLAN_CHANGED` history.
- Manual active/inactive status updates write `ACTIVATED` or `DEACTIVATED` history.
- Renewals write `RENEWED` history.

Validation:

- Centralized in `customerService.validateCustomerPayload`.
- Normalizes email, phone, and plan names.

Error handling:

- 400 validation errors.
- 409 duplicate customers.
- 404 missing customer.
- 500 unexpected errors.

### Subscription Conversion Module

Purpose:

- Converts won CRM leads into CRM customers and triggers ERP invitation flow.

Technical implementation:

- `controllers/subscriptionController.js`.
- Uses PostgreSQL transaction and `SELECT ... FOR UPDATE` to lock the lead.
- Reuses existing customer if the lead is already converted.
- Calls `triggerLeadWonInvitation` after CRM commit.

Database operations:

- Reads `leads`.
- Inserts `customers`.
- Inserts `subscription_history`.
- Updates `leads.is_customer`.
- Reads `plans` through `getPlanForSubscription`.

Business rules:

- No duplicate customer for same lead.
- If lead is already marked converted but no customer exists, returns 409.
- ERP invitation failure returns a partial-success error indicating CRM customer exists but invitation failed.

### Plan Module

Purpose:

- Exposes CRM subscription plans for CRM admin UI and public website pricing sync.

Technical implementation:

- `controllers/planController.js`.
- `GET /api/plans` reads all plans and all plan features, nests matching features under each plan.
- `PUT /api/plans/:id` updates plan fields, deletes old feature rows, and inserts submitted feature names.

Database operations:

- Reads `plans`, `plan_features`.
- Updates `plans`.
- Deletes/inserts `plan_features`.

Business rules:

- Public website filters inactive/disabled plans client-side based on `is_active`, `active`, `enabled`, `status`, or `plan_status` fields if present.

### Task Module

Purpose:

- Creates and tracks CRM tasks assigned to employees.

Technical implementation:

- `controllers/taskController.js`.
- Resolves assignee via `utils/notifications.getTeamMember`.
- Creates CRM notification after task assignment.
- Provides task status and task update/work-note APIs.

Database operations:

- CRUD on `tasks`.
- Writes `task_updates`.
- Writes `notifications`.

Business rules:

- Task title, description, assignee, priority, and due date are required.
- Due date cannot be in the past.
- Employee can view/add task updates only for assigned task when `employee_id` query/body is supplied.

Validation:

- Priority must be `High`, `Medium`, or `Low`.
- Status must be one of `Open`, `In Progress`, `Completed`, `Done`, `Closed`.
- Title length 3 to 120.
- Description minimum 10.

### Ticket Module

Purpose:

- Manages CRM support/workspace tickets, assignment, status, history, and stats.

Technical implementation:

- `controllers/ticketController.js`.
- Generates `TIK-INC-0001` or `TIK-REQ-0001` using `ticket_number_counters`.
- Validates ticket type as `incident` or `request`.
- Resolves assignee and validates department match.
- Writes status history when state changes.
- Creates notifications for assignment and status change.

Database operations:

- CRUD on `tickets`.
- Reads/writes `ticket_number_counters`.
- Writes `ticket_history`.
- Writes `notifications`.

Business rules:

- Caller and description are required.
- Assigned member must exist.
- Assigned member must belong to selected department if department is supplied.
- `Resolved` status sets `resolved_at`.

### Notification Module

Purpose:

- Stores and exposes CRM employee notifications.

Implementation:

- `controllers/notificationController.js` and `utils/notifications.js`.
- Supports listing, unread count, and marking notifications read.

Database operations:

- Reads/writes `notifications`.

### Department Module

Purpose:

- Powers department dashboards, department member management, performance metrics, department health, and sales dashboard data.

Implementation:

- `controllers/departmentController.js`.
- `routes/departmentRoutes.js` exposes summary, stats, performance, performance years, health, sales dashboard, sales member due-today tasks, and department member CRUD.

Database operations:

- Uses CRM employee/task/ticket/customer/lead data depending on endpoint.

### Dashboard Module

Purpose:

- Provides CRM dashboard summary statistics.

Implementation:

- `controllers/dashboardController.js`.
- `routes/dashboardRoutes.js` exposes `GET /api/dashboard/stats`.

### CRM Integration Module

Purpose:

- Bridges CRM customer/lead/subscription lifecycle with ERP invitations and account status.

Implementation files:

- `integration/controllers/integrationController.js`
- `integration/routes/integrationRoutes.js`
- `integration/services/erpApiClient.js`
- `integration/services/leadWonIntegrationService.js`
- `integration/services/customerStatusSyncService.js`
- `integration/services/directPricingPurchaseService.js`
- `integration/middleware/apiKeyAuth.js`
- `integration/config/integrationConfig.js`

Workflow:

1. Lead conversion builds an ERP invitation payload.
2. `crm_erp_customer_mappings` is checked for existing completed or pending mapping.
3. If no completed mapping exists, CRM sends invitation request to ERP.
4. ERP returns invitation/customer IDs.
5. CRM sends invitation email using `sendErpInvitationEmail`.
6. CRM updates mapping and customer ERP reference fields.
7. ERP later sends status events to CRM through integration routes.

Business rules:

- Idempotency key `crm-lead-{lead.id}-customer-{customer.id}` prevents duplicate invitations.
- Completed invitation mappings are reused.
- Pending mappings are not duplicated.
- Direct pricing purchase uses `ensurePaidPricingCustomer` through `directPricingPurchaseService`.

### CRM Scheduler Modules

Files:

- `scripts/followUpReminder.js`
- `scripts/subscriptionExpiry.js`
- `services/followUpReminderService.js`
- `services/subscriptionExpiryService.js`

Follow-up reminders:

- Use `node-cron`.
- Read lead follow-up fields.
- Prevent duplicates through reminder sent fields and unique notification index.

Paid subscription expiry:

- Default reminder days from `SUBSCRIPTION_REMINDER_DAYS` or `30,7,1`.
- Sends renewal reminder for paid active customers at configured intervals.
- Uses `crm_erp_status_events` event IDs to reserve processing and prevent duplicate reminders.
- On expiry, sends expiry email, marks CRM subscription expired, calls ERP status update to disable login, writes subscription history, and creates sales follow-up task.
- Does not delete ERP account or customer data.

## ERP Modules

### ERP Auth Module

Purpose:

- Signup/login for ERP admin users and company list retrieval.

Implementation:

- `src/routes/authRoute.js` contains handlers inline.
- Uses Prisma `User` and `Company`.
- Uses bcrypt hashing and JWT.

Business rules:

- Duplicate email rejected.
- Login blocked when `isActive` is false.
- Role must be `Admin` or `Site_Engineer`.

### ERP Invitation Module

Purpose:

- Receives CRM lead/customer invitation requests and creates ERP invitation records.

Implementation:

- `src/services/invitationService.js`.
- `src/routes/invitationRoutes.js`.
- `src/controllers/invitationController.js`.

Workflow:

1. Normalize CRM payload.
2. Check existing invitation by idempotency key, CRM lead ID, or CRM customer ID.
3. Resolve company from requested company ID, `ERP_DEFAULT_COMPANY_ID`, or first company.
4. Reuse client by company/email/phone or create draft client.
5. Create `CrmInvitation`.
6. Format invitation ID as `ERP-INV-000001`.

Business rules:

- CRM invitation is idempotent.
- Existing client can be reused.
- Missing company context returns 400.

### ERP Registration Module

Purpose:

- Lets invited CRM customers register and create their own ERP password.

Implementation:

- `src/controllers/registrationController.js`.
- `src/services/invitationService.js`.
- `src/utils/invitationValidation.js`.

Workflow:

1. `GET /api/registration/invitations/:invitationId` validates invitation is `INVITED`.
2. `POST /api/registration/invitations/:invitationId/register` validates registration payload.
3. Service locks invitation by changing status from `INVITED` to `REGISTERING`.
4. Creates ERP `User` with bcrypt-hashed submitted password.
5. Updates invitation to `REGISTERED`.
6. Sends welcome email.
7. If invitation payload was pricing purchase, activates subscription immediately.

Business rules:

- Used invitations cannot be reused by another email.
- Duplicate ERP user email is rejected.
- Registration is not used for direct website purchase flow that creates ERP users automatically.

### ERP Subscription Sync Module

Purpose:

- Owns ERP trial lifecycle, paid activation, pricing customer lookup, direct website purchase account creation/reuse, CRM status sync, and trial expiry.

Implementation:

- `src/services/subscriptionSyncService.js`.
- `src/controllers/subscriptionSyncController.js`.
- `src/routes/subscriptionSyncRoutes.js`.

Core functions:

- `startFreeTrial`
- `activateSubscription`
- `expireTrials`
- `getSubscriptionStatus`
- `getPricingCustomerDetails`
- `setSubscriptionStatus`
- `processPricingPurchaseSuccess`
- `scheduleTrialExpiryJob`

Business rules:

- Trial duration defaults to `ERP_TRIAL_DAYS` or 7.
- Trial activation requires ERP user linked to CRM customer and ERP customer ID.
- Active subscription skips trial.
- Subscription activation is idempotent by event ID and plan.
- ERP-to-CRM sync is stored in `CustomerSubscription.crmSyncStatus`.
- Trial expiry disables ERP login by setting `isActive=false`, `accountStatus=TRIAL_EXPIRED`, `subscriptionStatus=TRIAL_EXPIRED`.
- Pricing purchase flow is explicitly separated into `TRIAL_UPGRADE` and `DIRECT_WEBSITE_PURCHASE`.

Trial upgrade purchase:

- Requires existing ERP user.
- Reuses existing ERP credentials.
- Activates subscription.
- Sends account-ready email without temporary password.

Direct website purchase:

- Calls CRM to create/reuse paid pricing customer.
- Finds ERP user by user/customer/CRM/ERP/email reference.
- Creates ERP user only if none exists.
- Generates secure temporary password using `crypto.randomInt`.
- Hashes temporary password using `bcryptjs.hash`.
- Activates subscription.
- Sends account-ready email.
- Does not send invitation.

### ERP Webhook and Payment Notification Module

Purpose:

- Handles Razorpay server-side captured payment events and records notifications.

Implementation:

- `src/routes/webhookRoute.js`.
- Mounted before JSON middleware as `/webhook` because it uses `express.raw`.

Workflow:

1. Reads `x-razorpay-signature`.
2. Computes HMAC SHA-256 using `RAZORPAY_WEBHOOK_SECRET`.
3. Ignores non-`payment.captured` events.
4. Extracts customer data from Razorpay payment notes.
5. Prevents duplicate processing using `PaymentNotification.paymentId`.
6. If ERP/CRM references exist, calls `processPricingPurchaseSuccess`.
7. Otherwise legacy path checks existing ERP user, creates user through superadmin route, records payment notification, emails superadmin and customer.

Business rules:

- Duplicate payment ID is ignored.
- Existing ERP reference path delegates to subscription sync.
- Signature failure returns 400.

### ERP Project Module

Purpose:

- Manages company-scoped projects, progress, and project files.

Implementation:

- `src/controllers/projectController.js`.
- `src/routes/projectRoute.js`.
- `src/middlewares/projectMiddleware.js`.

Database operations:

- CRUD on `Project`.
- Reads `Engineer` for assignment validation.
- Reads/writes `File`.
- Deletes uploaded files from filesystem when deleting project/file.

Business rules:

- Project name, client name, and location are required.
- Project IDs are generated as `PRJ001`, with collision fallback.
- Assigned engineer must belong to same company.
- Progress must be 0 to 100.
- Admin can update project progress; site engineer can update only assigned project.

### ERP Material Module

Purpose:

- Manages material catalog, material dashboards, usage stats, categories, and files.

Implementation:

- `src/controllers/materialController.js`.
- `src/routes/materialRoutes.js`.
- `src/config/multerConfig.js`.

Database operations:

- CRUD on `Material`.
- Reads `ProjectMaterial` and `MaterialUsage`.
- Deletes material files from disk on delete/update removal.

Business rules:

- Name, category, and unit are required.
- Material ID generated by `generateMaterialId`.
- Material cannot be deleted if assigned to projects.
- File URLs are stored as string arrays.

### ERP Project Material Module

Purpose:

- Assigns materials to projects and tracks assigned/used quantities.

Implementation:

- `src/controllers/projectMaterialController.js`.
- `src/routes/projectMaterialRoutes.js`.

Database operations:

- CRUD on `ProjectMaterial`.
- Enforces unique project/material relationship through Prisma schema.

### ERP Material Request Module

Purpose:

- Lets employees request materials and lets admins approve/reject/comment.

Implementation:

- `src/controllers/materialRequestController.js`.
- `src/routes/materialRequestRoutes.js`.

Database operations:

- CRUD/status updates on `MaterialRequest`.
- Reads related project/material/engineer.
- Creates notifications.
- Stores uploaded file paths.

Business rules:

- Admin-only routes protect pending/all/approve/reject/comment endpoints.
- Employee can create and view own requests.

### ERP Usage Log Module

Purpose:

- Tracks material usage by engineer/project/material.

Implementation:

- `src/controllers/usageLogController.js`.
- `src/routes/usageLogRoutes.js`.

Database operations:

- CRUD on `MaterialUsage`.

### ERP Notification Module

Purpose:

- Provides ERP notifications for engineers/admins.

Implementation:

- `src/controllers/notificationController.js`.
- `src/routes/notificationRoutes.js`.

Database operations:

- Reads/writes `Notification`.

### ERP Engineer Module

Purpose:

- Manages site engineer login, profile, company-scoped engineer records, and assigned project access.

Implementation:

- `src/routes/engineerRoute.js`.
- Uses JWT with `type: "engineer"`.
- Uses multer for profile image uploads.

Database operations:

- CRUD on `Engineer`.
- Reads assigned `Project` records.

Business rules:

- Engineer username/empId are unique per company in Prisma schema.
- Engineer token bypasses `User.isActive` check because engineers are stored separately.

### ERP User/Profile Module

Purpose:

- Manages ERP user profile, password change, logo upload, employees, and user listing.

Implementation:

- `src/controllers/userController.js`.
- `src/routes/userRoute.js`.

Database operations:

- Reads/updates `User`.
- Uploads company logo via multer.

### ERP Super Admin Module

Purpose:

- Creates, updates, disables/enables, deletes, lists, and exports ERP users.

Implementation:

- `src/routes/superadminRoute.js`.
- `src/controllers/Userexportcontroller.js`.

Database operations:

- Creates `Company` and `User`.
- Updates `User.isActive`.
- Exports company-scoped data.

### ERP Financial Module

Purpose:

- Manages project financial records and summary.

Implementation:

- `src/routes/financialRoutes.js`.
- Uses inline route handlers with Prisma.

Database operations:

- Reads projects.
- CRUD on financial transaction records.
- Produces summary.

### ERP Contract Module

Purpose:

- Manages contracts tied to projects.

Implementation:

- `src/controllers/contractController.js`.
- `src/routes/contractRoutes.js`.

Database operations:

- CRUD on `Contract`.

### ERP Labour Module

Purpose:

- Manages labour records, labour uploads, project labour assignment, and payments.

Implementation:

- `src/controllers/labourController.js`.
- `src/services/labourService.js`.
- `src/routes/labourRoutes.js`.

Database operations:

- CRUD on `Labour`.
- Writes `LabourPayment`.

### ERP Billing Module

Purpose:

- Manages bills/invoices and bill line items.

Implementation:

- `src/controllers/billingController.js`.
- `src/routes/billingRoutes.js`.

Database operations:

- CRUD on `Bill`.
- Writes `BillItem`.
- Supports bill status update.

### ERP Daily Progress Module

Purpose:

- Captures daily progress updates from engineers.

Implementation:

- `src/routes/dailyProgressRoutes.js`.

Database operations:

- CRUD/list operations on `daily_progress_updates`.

### ERP Report Module

Purpose:

- Generates usage PDF reports.

Implementation:

- `src/controllers/reportController.js`.
- `src/routes/reportRoutes.js`.
- Uses `pdfkit`.

## Public Website Modules

### Routing

File: `Vconstech-site-master/src/App.jsx`

Routes include home, pricing, payment success/failure, contact, about, blog, project management, support, and invitation registration.

### Pricing Module

File: `Vconstech-site-master/src/pages/Pricing.jsx`

Purpose:

- Displays CRM-managed subscription plans.
- Supports trial customer auto-fetch from ERP.
- Supports direct website customer checkout.
- Opens Razorpay checkout.

Technical implementation:

- Reads ERP API base from `VITE_ERP_API_BASE_URL`, `VITE_API_BASE_URL`, or localhost fallback.
- Reads CRM API base from `VITE_CRM_API_BASE_URL`, `VITE_API_BASE_URL`, or localhost fallback.
- Fetches trial/customer details from `GET /api/subscription-sync/pricing/customer` when URL contains customer identifiers.
- Fetches plans from CRM `GET /api/plans`.
- Filters inactive plans client-side.
- Converts CRM plan rows and `plan_features` into website card data.
- Locks fetched trial customer details in checkout form.
- Prevents purchasing the same already-active plan.
- Loads Razorpay checkout script dynamically.

Business rules:

- Plans are no longer hardcoded for paid display; they come from CRM.
- Inactive/disabled/archived plans are not shown.
- Trial customers are identified by URL parameters such as `userId`, `customerId`, `crmCustomerId`, `erpCustomerId`, or `email`.
- Trial upgrade purchases pass `purchaseFlow=TRIAL_UPGRADE`.
- Direct website purchases pass `purchaseFlow=DIRECT_WEBSITE_PURCHASE`.

### Payment Result Module

File: `Vconstech-site-master/src/pages/PaymentResult.jsx`

Purpose:

- Shows payment success/failure screen.
- On success, calls ERP pricing purchase success endpoint.

Technical implementation:

- Reads URL query params for plan, payment ID, purchase flow, customer references, and direct customer fields.
- Calls `POST /api/subscription-sync/pricing/purchase-success`.
- Shows ERP activation status.
- Provides link to ERP login.

### Invitation Registration Module

File: `Vconstech-site-master/src/pages/InvitationRegistration.jsx`

Purpose:

- Public registration page for invited CRM customers.

Workflow:

- Fetches invitation from ERP registration endpoint.
- Posts registration payload to ERP.
- Starts trial after registration through subscription sync invitation start-trial route.

### Contact and Floating Buttons

Files:

- `src/pages/Contact.jsx`
- `src/components/FloatingButtons.jsx`
- `src/config/emailjs.js`

Purpose:

- Sends contact and customer reply emails through EmailJS.

## CRM Frontend Modules

### Routing and Layout

Files:

- `vsoft-spilit-backup/Vconstech/src/App.jsx`
- `src/components/layout/DashboardLayout.jsx`
- `src/components/layout/Sidebar.jsx`
- `src/components/layout/Header.jsx`

Implementation:

- `/` renders CRM login.
- Registration invitation routes are public.
- All dashboard routes are wrapped in `ProtectedRoute`, which checks `localStorage.employee`.
- Main dashboard uses layout with sidebar/header.

### Lead UI

Files:

- `components/leads/AddleadForm.jsx`
- `EditLeadPage.jsx`
- `LeadCard.jsx`
- `LeadPipelineColumn.jsx`
- `LeadPipelineSection.jsx`
- `LeadFilterBar.jsx`
- `LeadStatsCard.jsx`
- `LeadStatsSection.jsx`
- `LeadsViewPage.jsx`
- `Pages/LeadSales.jsx`

Purpose:

- Lead form, lead board/list, filters, stats, view/edit details, and conversion actions.

### Customer UI

Files:

- `components/customer/Customerform.jsx`
- `CustomerTable.jsx`
- `CustomerStats.jsx`
- `CustomerToolbar.jsx`
- `CustomerViewPanel.jsx`
- `CustomerActionMenu.jsx`
- `CustomerMobileCards.jsx`
- `CustomerSearch.jsx`
- `Pages/CustomerPage.jsx`

Purpose:

- Customer listing, details, creation/editing, status, reminders, and renewal UI.

### Subscription Plan UI

Files:

- `components/subscription/subscriptionplans.jsx`
- `components/subscription/PlanEdit.jsx`
- `table/*`
- `filters/*`
- `stats/SubscriptionStats.jsx`
- `modal/*`
- `Pages/SubscriptionPage.jsx`

Purpose:

- Displays CRM subscription plans/customers, filters, edit plan modal, reminder modal, stats, and table/mobile views.

### Team Member UI

Files:

- `components/TeamMember/*`
- `Pages/TeamMembers.jsx`
- `utils/memberValidation.js`

Purpose:

- Add/edit/view team members, assign tasks, team stats, table, validation, action menus.

### Ticket and Workspace UI

Files:

- `components/tickets/*`
- `components/Employee/Ticket.jsx`
- `Pages/Workspacepage.jsx`

Purpose:

- Create/edit tickets, ticket history drawer, employee ticket workspace, task/ticket interaction.

### Department UI

Files:

- `Pages/department/*`
- `components/department/*`

Purpose:

- Sales, support, marketing, and technical workspaces.
- Department stats, member cards, health overview, ticket tables, marketing board, sales tasks and charts.

## ERP Frontend Modules

### Routing

File: `Server_codes/Vconstech_frontend/src/App.jsx`

Routes include login, dashboard, project, material, contract, financial, billing, file management, labour management, engineer pages, profile, and super admin screens.

### ERP Admin Pages

- `pages/Interiors/Dashboard.jsx` - admin dashboard.
- `ProjectManagement.jsx` - project list and management.
- `MaterialManagement.jsx` - material dashboard/catalog/requests.
- `FinancialManagement.jsx` - financial views.
- `ContractManagement.jsx` - contract UI.
- `FileManagement.jsx` - project file management.
- `Billing.jsx` and `pages/billing-refactored/*` - billing form/list/state/calculations/printing.
- `AdminLabourManagemet.jsx` - labour management.
- `AddEngineers.jsx` - engineer management.
- `Profile.jsx` - profile/password/logo.

### ERP Employee Pages

- `EmployeeDashboard.jsx` - engineer dashboard.
- `EmployeeMaterialManagement.jsx` - engineer material workflows.
- `EmployeeFileManagement.jsx` - engineer file workflows.
- `LabourManagement.jsx` - employee labour view.

### ERP Super Admin Pages

- `Superlogin.jsx` - super admin login screen.
- `CreateUser.jsx` - create ERP user.
- `UsersPage.jsx` - manage/export users.

### ERP Frontend API Clients

- `api/projectAPI.js`
- `api/materialAPI.js`
- `api/materialService.js`
- `api/labourAPI.js`
- `api/financialAPI.js`
- `api/contractAPI.js`
- `api/engineerService.js`
- `api/costCalculationService.js`

These wrap calls to `VITE_API_URL` or `/api` defaults.

## Complete Business Workflows

### CRM Lead to Trial to Paid Upgrade

1. CRM user creates lead in CRM.
2. Lead is marked/converted as customer through `POST /api/leads/:id/convert-to-customer`.
3. CRM creates customer if not already linked to the lead.
4. CRM writes `subscription_history` with `NEW`.
5. CRM sends ERP invitation request.
6. ERP creates/reuses client and creates `CrmInvitation`.
7. CRM sends invitation email.
8. Customer opens invitation registration page.
9. ERP validates invitation.
10. Customer registers and creates password.
11. ERP creates `User`, links CRM IDs and ERP customer ID.
12. ERP marks invitation registered.
13. Trial starts through subscription sync.
14. ERP records `CustomerSubscription` event and syncs CRM status.
15. Day 7 pricing link brings customer to website pricing with identifiers.
16. Website auto-fetches ERP customer details and locks checkout fields.
17. Customer pays.
18. Payment result calls ERP `pricing/purchase-success` with `TRIAL_UPGRADE`.
19. ERP finds existing user and calls `activateSubscription`.
20. Existing ERP login credentials continue.
21. No invitation or registration is sent for the paid upgrade.

### Direct Website Paid Purchase

1. Customer visits website pricing.
2. Pricing plans are fetched from CRM `GET /api/plans`.
3. Customer selects a paid plan.
4. Customer enters name, company, email, and phone.
5. Razorpay checkout completes.
6. Payment result calls ERP `pricing/purchase-success` with `DIRECT_WEBSITE_PURCHASE`.
7. ERP calls CRM direct pricing purchase endpoint to create/reuse CRM customer.
8. ERP finds existing ERP user by references/email.
9. If no ERP user exists, ERP creates an Admin user with secure temporary password and bcrypt hash.
10. ERP activates subscription through `activateSubscription`.
11. ERP sends account-ready email.
12. No invitation is sent and no registration page is required.

### Plan Synchronization

1. CRM admin edits plans in CRM subscription plan UI.
2. CRM backend updates `plans` and `plan_features`.
3. Public website pricing fetches `GET /api/plans`.
4. Website maps active CRM plans into pricing cards.
5. Disabled/inactive plans are filtered and cannot be selected.

### Paid Renewal and Expiry Lifecycle

1. CRM scheduler runs subscription expiry job.
2. Reminder phase checks paid active customers whose `renewal_date` is 30, 7, or 1 day away.
3. Event reservation in `crm_erp_status_events` prevents duplicate reminder emails.
4. Expiry phase finds paid customers whose renewal date has passed or unfinished expiry events.
5. Sends expiry email.
6. Marks CRM customer payment/subscription status as `Subscription Expired`.
7. Writes `EXPIRED` subscription history.
8. Calls ERP status update with `isActive=false`.
9. Creates CRM sales follow-up task.
10. ERP account and customer data are preserved.

## Data Flow

### CRM to ERP Invitation Data

CRM lead/customer fields are mapped into:

- `source: CRM`
- `event: LEAD_WON`
- `idempotencyKey`
- `crmLeadId`
- `crmCustomerId`
- `customer.name`
- `customer.companyName`
- `customer.email`
- `customer.phone`
- `customer.address`
- `customer.location`
- `customer.channel`
- `customer.subscriptionPlan`
- `customer.paymentStatus`

ERP stores the payload in `CrmInvitation.requestPayload`.

### ERP to CRM Subscription Status Data

ERP subscription events send:

- `eventId`
- `crmCustomerId`
- `crmLeadId`
- `erpCustomerId`
- `status`
- trial dates or purchase date
- plan when applicable

CRM stores status events in `crm_erp_status_events` and updates `customers`.

### Website Pricing Purchase Data

Website sends to ERP:

- `purchaseFlow`
- `userId`
- `customerId`
- `crmCustomerId`
- `erpCustomerId`
- `name`
- `companyName`
- `email`
- `phone`
- `plan`
- `paymentId`

ERP uses those to route trial upgrade versus direct website purchase.

## Validation Logic

CRM validation:

- Lead names, company, phone, email, status, channel, date, plan, and requirements are validated in `leadController.js`.
- Customer validation and duplicate checks are centralized in `customerService.js`.
- Task validation is in `taskController.js`.
- Ticket validation is in `ticketController.js`.
- CRM auth validates department and password.

ERP validation:

- Auth validates required fields, role, duplicate email, active account.
- Invitation registration validation is in `utils/invitationValidation.js`.
- Project controller validates required fields, company ownership, engineer ownership, progress range.
- Material controller validates required catalog fields and deletion constraints.
- Razorpay webhook validates signature.
- API key middleware validates configured API key for protected sync endpoints.

Website validation:

- Free trial/contact forms validate required fields and email/phone formats.
- Checkout validates customer fields before Razorpay.
- Pricing page prevents same active plan purchase.

## Error Handling

CRM:

- Uses explicit `try/catch` in controllers.
- `middleware/errorHandler.js` returns a generic message with detailed error only in development.
- Integration controller wraps ERP errors and includes `code`/`details`.
- Subscription conversion returns a specific message when CRM conversion succeeded but ERP invitation failed.

ERP:

- Controllers and routes return module-specific 400/401/403/404/409/500 responses.
- Subscription sync functions throw errors with `statusCode` and `details`.
- Webhook returns 400 for missing/invalid signature and safely ignores unrelated events.
- Trial/CRM sync failures can leave events pending for retry.

## Email Services

CRM email:

- `config/email.js` creates Nodemailer transport from `EMAIL_USER` and `EMAIL_PASS`.
- `utils/emailUtil.js` sends password reset, ERP invitation, subscription reminder, expiry, and related CRM emails.

ERP email:

- `src/utils/mailer.js` creates SMTP transport from `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, and `SMTP_FROM`.
- Used by registration welcome emails, direct purchase account-ready emails, subscription activated emails, webhook superadmin/customer emails.

Website email:

- `src/config/emailjs.js` reads `VITE_EMAILJS_*`.
- Contact/free trial/floating buttons use EmailJS client-side.

## Cron Jobs and Background Tasks

CRM:

- `scripts/followUpReminder.js` schedules lead follow-up reminders.
- `scripts/subscriptionExpiry.js` schedules paid renewal reminder and expiry job. Default cron expression is `15 0 * * *`.
- `server.js` starts these scheduler scripts during app startup.

ERP:

- `subscriptionSyncService.scheduleTrialExpiryJob()` uses `setInterval`.
- Default interval is `ERP_TRIAL_EXPIRY_INTERVAL_MS` or 24 hours.
- It runs immediately once at startup, then repeats.

## Environment Variables

CRM backend:

- `PORT`
- `DATABASE_URL`
- `EMAIL_USER`
- `EMAIL_PASS`
- `ERP_BASE_URL`
- `ERP_API_KEY`
- `ERP_WEBHOOK_SECRET`
- `ERP_API_TIMEOUT_MS`
- `ERP_API_RETRY_ATTEMPTS`
- `ERP_API_RETRY_DELAY_MS`
- `ERP_INVITATION_PATH`
- `ERP_CUSTOMER_PATH`
- `ERP_CUSTOMER_STATUS_PATH`
- `CRM_INVITATION_FRONTEND_URL`
- `CRM_FRONTEND_URL`
- `SUBSCRIPTION_REMINDER_DAYS`
- `SUBSCRIPTION_EXPIRY_CRON`
- `VERIFY_BASE_URL`

ERP backend:

- `PORT`
- `DATABASE_URL`
- `JWT_SECRET`
- `CLIENT_URL`
- `BASE_URL`
- `ERP_API_KEY`
- `ERP_TRIAL_DAYS`
- `ERP_TRIAL_EXPIRY_INTERVAL_MS`
- `ERP_LOGIN_URL`
- `ERP_FRONTEND_URL`
- `ERP_INVITATION_FRONTEND_URL`
- `ERP_DEFAULT_COMPANY_ID`
- `CRM_BASE_URL`
- `CRM_API_KEY`
- `CRM_API_TIMEOUT_MS`
- `CRM_API_RETRY_ATTEMPTS`
- `CRM_API_RETRY_DELAY_MS`
- `SMTP_HOST`
- `SMTP_PORT`
- `SMTP_SECURE`
- `SMTP_USER`
- `SMTP_PASS`
- `SMTP_FROM`
- `RAZORPAY_WEBHOOK_SECRET`
- `SUPERADMIN_EMAIL`
- `NODE_ENV`

Public website:

- `VITE_RAZORPAY_KEY_ID`
- `VITE_ERP_API_BASE_URL`
- `VITE_CRM_API_BASE_URL`
- `VITE_API_BASE_URL`
- `VITE_ERP_LOGIN_URL`
- `VITE_EMAILJS_SERVICE_ID`
- `VITE_EMAILJS_CUSTOMER_REPLY_TEMPLATE_ID`
- `VITE_EMAILJS_ADMIN_NOTIFICATION_TEMPLATE_ID`
- `VITE_EMAILJS_CONTACT_TEMPLATE_ID`
- `VITE_EMAILJS_PAYMENT_TEMPLATE_ID`
- `VITE_EMAILJS_PUBLIC_KEY`

ERP frontend:

- `VITE_API_URL`

CRM frontend:

- `VITE_ERP_API_URL`
- API base values in `src/config/api.js`.

## Third-party Integrations and Dependencies

CRM backend:

- Express
- PostgreSQL `pg`
- bcryptjs
- Nodemailer
- node-cron
- Axios
- Multer
- dotenv
- CORS

ERP backend:

- Express
- Prisma
- PostgreSQL
- bcrypt/bcryptjs
- jsonwebtoken
- Nodemailer
- Multer
- ExcelJS
- PDFKit
- Socket.IO
- Axios

Website:

- React
- Vite
- Razorpay checkout script
- EmailJS
- GSAP
- Tailwind
- Lucide React

Frontends:

- React Router
- Axios
- Recharts
- jsPDF/jsPDF autotable
- Tailwind
- Lucide React
- Socket.IO client in ERP frontend

## Security Implementation

Implemented security controls:

- ERP JWT authentication with 7-day expiry.
- ERP role authorization middleware.
- ERP active-account enforcement on every authenticated admin/user request.
- Engineer JWT type separation.
- CRM password hashing with bcryptjs.
- ERP password hashing with bcryptjs/bcrypt.
- CRM reset token generation with cryptographic randomness and 15-minute expiry.
- Direct website temporary password generation with `crypto.randomInt`.
- Razorpay webhook HMAC signature verification.
- API-key middleware for CRM/ERP integration endpoints.
- Company scoping in ERP project/material/financial queries.
- Duplicate prevention through unique constraints and application-level duplicate checks.
- Idempotency for CRM invitations, subscription events, payment notifications, renewal reminders, and expiry events.

Security gaps visible in implementation:

- CRM frontend protected routes rely on localStorage employee state rather than a signed token.
- Some frontend defaults include live-looking public keys or service IDs in source fallback values.
- Some ERP routes contain verbose console logging of request/user details.
- Legacy webhook path uses internal fetch to localhost superadmin route.

## Important Files and Responsibilities

### CRM Backend

- `server.js` - boots CRM API, runs schema merge, mounts routes, starts schedulers.
- `database/ensureSchema.js` - startup schema compatibility and integration tables.
- `controllers/authController.js` - CRM employee auth/password flows.
- `controllers/leadController.js` - lead CRUD and validation.
- `controllers/subscriptionController.js` - lead-to-customer conversion and subscription history.
- `controllers/customerController.js` - customer CRUD, status, renewal, reminder.
- `controllers/planController.js` - plan read/update and features replacement.
- `controllers/taskController.js` - task CRUD/status/updates/notifications.
- `controllers/ticketController.js` - ticket CRUD/status/history/stats/notifications.
- `services/customerService.js` - customer validation, duplicate checks, paid pricing customer creation/reuse.
- `services/subscriptionDateService.js` - plan duration and subscription date calculation.
- `services/subscriptionExpiryService.js` - paid reminder and expiry lifecycle.
- `integration/services/leadWonIntegrationService.js` - CRM lead won invitation idempotency and email.
- `integration/services/customerStatusSyncService.js` - ERP status event handling and follow-up task creation.
- `integration/services/directPricingPurchaseService.js` - direct paid website CRM customer creation/reuse.
- `integration/services/erpApiClient.js` - outbound ERP API client with retry behavior.

### ERP Backend

- `server.js` - boots ERP API and mounts webhook before JSON middleware.
- `prisma/schema.prisma` - authoritative ERP model definitions.
- `src/routes/authRoute.js` - signup/login/company list.
- `src/middlewares/authMiddlewares.js` - JWT auth and role checks.
- `src/services/invitationService.js` - CRM invitation creation and registration.
- `src/controllers/registrationController.js` - public registration endpoints and welcome email.
- `src/services/subscriptionSyncService.js` - trial, activation, pricing, direct purchase, expiry.
- `src/routes/webhookRoute.js` - Razorpay webhook and payment notification behavior.
- `src/controllers/projectController.js` - project CRUD/progress/files.
- `src/controllers/materialController.js` - material catalog/stats/files.
- `src/controllers/materialRequestController.js` - material request workflow.
- `src/controllers/billingController.js` - bill/invoice operations.
- `src/controllers/contractController.js` - contracts.
- `src/controllers/labourController.js` - labour and payments.
- `src/utils/mailer.js` - ERP SMTP email sender.

### Public Website

- `src/pages/Pricing.jsx` - CRM plan sync, pricing cards, checkout, trial customer auto-fetch.
- `src/pages/PaymentResult.jsx` - payment result and ERP activation call.
- `src/pages/InvitationRegistration.jsx` - public invitation registration.
- `src/pages/Contact.jsx` - contact form email workflow.
- `src/config/emailjs.js` - EmailJS config.

### CRM Frontend

- `src/App.jsx` - route protection and page routing.
- `src/components/leads/AddleadForm.jsx` - lead creation form.
- `src/components/customer/Customerform.jsx` - customer form.
- `src/components/subscription/subscriptionplans.jsx` - subscription plan UI.
- `src/components/subscription/PlanEdit.jsx` - plan editing.
- `src/components/layout/Sidebar.jsx` - CRM navigation.
- `src/Pages/Registration/InvitationRegistration.jsx` - CRM-hosted registration page variant.

### ERP Frontend

- `src/App.jsx` - ERP route tree.
- `src/components/Login.jsx` - admin login.
- `src/components/Employee/EmployeeLogin.jsx` - engineer login.
- `src/pages/Interiors/ProjectManagement.jsx` - project management UI.
- `src/pages/Interiors/MaterialManagement.jsx` - material UI.
- `src/pages/Interiors/Billing.jsx` and `pages/billing-refactored/*` - billing UI.
- `src/pages/SuperAdmin/UsersPage.jsx` - super admin users.

## Sequence Diagrams

### CRM Lead to Trial

```mermaid
sequenceDiagram
  participant CRM as CRM Frontend
  participant CRMB as CRM Backend
  participant ERP as ERP Backend
  participant Mail as Email Service
  participant Web as Public/Registration Page

  CRM->>CRMB: POST /api/leads/:id/convert-to-customer
  CRMB->>CRMB: Lock lead, create/reuse customer
  CRMB->>CRMB: Insert subscription_history NEW
  CRMB->>ERP: POST /api/invitations
  ERP->>ERP: Create/reuse client and CrmInvitation
  ERP-->>CRMB: invitationId, erpCustomerId
  CRMB->>Mail: Send ERP invitation email
  Web->>ERP: GET /api/registration/invitations/:id
  Web->>ERP: POST /api/registration/invitations/:id/register
  ERP->>ERP: Create ERP User with hashed password
  Web->>ERP: POST /api/subscription-sync/invitations/:id/start-trial
  ERP->>ERP: Mark TRIAL_ACTIVE
  ERP->>CRMB: Send customer status event
```

### Trial Upgrade Purchase

```mermaid
sequenceDiagram
  participant Email as Day 7 Email
  participant Site as Website Pricing
  participant ERP as ERP Backend
  participant CRM as CRM Backend

  Email->>Site: Pricing link with customer identifiers
  Site->>ERP: GET /subscription-sync/pricing/customer
  ERP-->>Site: Existing ERP customer details
  Site->>Site: Show read-only customer details
  Site->>Site: Razorpay payment
  Site->>ERP: POST /subscription-sync/pricing/purchase-success (TRIAL_UPGRADE)
  ERP->>ERP: Find existing ERP user
  ERP->>ERP: activateSubscription()
  ERP->>CRM: Sync SUBSCRIPTION_ACTIVE
  ERP-->>Site: Activated
```

### Direct Website Purchase

```mermaid
sequenceDiagram
  participant Site as Website Pricing
  participant ERP as ERP Backend
  participant CRM as CRM Backend
  participant Mail as Email Service

  Site->>CRM: GET /api/plans
  CRM-->>Site: Active/inactive CRM plans
  Site->>Site: Filter visible plans
  Site->>Site: Razorpay payment
  Site->>ERP: POST /subscription-sync/pricing/purchase-success (DIRECT_WEBSITE_PURCHASE)
  ERP->>CRM: Create/reuse direct pricing CRM customer
  CRM-->>ERP: CRM customer
  ERP->>ERP: Find or create ERP user
  ERP->>ERP: Hash temporary password if new user
  ERP->>ERP: activateSubscription()
  ERP->>Mail: Account ready email
```

### Paid Expiry Lifecycle

```mermaid
sequenceDiagram
  participant Cron as CRM Scheduler
  participant CRM as CRM DB/Services
  participant Mail as Email Service
  participant ERP as ERP Backend
  participant Sales as Sales Tasks

  Cron->>CRM: Find paid active subscriptions near expiry
  CRM->>CRM: Reserve reminder event
  CRM->>Mail: Send 30/7/1 day reminder
  Cron->>CRM: Find expired paid subscriptions
  CRM->>CRM: Reserve expiry event
  CRM->>Mail: Send expired email
  CRM->>CRM: Mark subscription expired
  CRM->>ERP: PUT customer status isActive=false
  CRM->>Sales: Create follow-up task
```

## Flowchart

```mermaid
flowchart TD
  A[Customer Source] --> B{Source Type}
  B -->|CRM Lead Won| C[CRM Convert Lead]
  C --> D[Create/Re-use CRM Customer]
  D --> E[Create ERP Invitation]
  E --> F[Customer Registers]
  F --> G[Start Trial]
  G --> H[Day 7 Pricing Link]
  H --> I[Trial Upgrade Purchase]
  I --> J[Reuse ERP User]
  J --> K[Activate Subscription]

  B -->|Website Pricing| L[Fetch CRM Plans]
  L --> M[Customer Pays]
  M --> N[Direct Website Purchase]
  N --> O[Create/Re-use CRM Customer]
  O --> P{ERP User Exists}
  P -->|Yes| Q[Reuse ERP User]
  P -->|No| R[Create ERP User with Temporary Password]
  Q --> K
  R --> K
```

## Configuration

CRM backend configuration:

- Database configured by `DATABASE_URL`.
- Email configured by `EMAIL_USER` and `EMAIL_PASS`.
- ERP integration configured by `ERP_BASE_URL`, `ERP_API_KEY`, path overrides, timeout and retry values.
- Scheduler behavior configured by `SUBSCRIPTION_EXPIRY_CRON` and `SUBSCRIPTION_REMINDER_DAYS`.

ERP backend configuration:

- Database configured by Prisma `DATABASE_URL`.
- JWT configured by `JWT_SECRET`.
- SMTP configured by `SMTP_*`.
- CRM integration configured by `CRM_BASE_URL`, `CRM_API_KEY`, timeout and retry values.
- Trial configured by `ERP_TRIAL_DAYS` and `ERP_TRIAL_EXPIRY_INTERVAL_MS`.
- Payment webhook configured by `RAZORPAY_WEBHOOK_SECRET`.

Frontend configuration:

- API URLs use `VITE_*` variables with localhost fallbacks.
- Website uses EmailJS `VITE_EMAILJS_*` and Razorpay key.

## Troubleshooting

- If CRM cannot send ERP invitations, check `ERP_BASE_URL`, `ERP_API_KEY`, ERP `/api/invitations`, and CRM `crm_erp_customer_mappings.error_payload`.
- If registration page says invitation unavailable, check ERP `CrmInvitation.status`.
- If trial customer pricing auto-fetch fails, check website URL identifiers and ERP `GET /api/subscription-sync/pricing/customer`.
- If public plans do not appear, check CRM `GET /api/plans`, CORS, CRM API base URL, and plan active/status fields.
- If duplicate reminder emails appear, inspect `crm_erp_status_events` event IDs for the affected customer/date.
- If ERP login is disabled unexpectedly, inspect ERP `User.isActive`, `accountStatus`, and CRM expiry events.
- If payment success screen says activation pending, inspect ERP subscription sync logs and payload to `pricing/purchase-success`.
- If project/material data is missing, check JWT company ID and company-scoped Prisma filters.

## Expected Outcome

The implementation provides:

- CRM sales lead conversion into customers and ERP invitation.
- ERP registration and trial activation.
- Trial upgrade purchase with existing ERP credentials.
- Direct website purchase with CRM customer creation/reuse and ERP user creation/reuse.
- CRM-managed subscription plans displayed on website pricing.
- Paid renewal reminders and expiry processing.
- ERP account disable/reactivation through subscription sync.
- CRM follow-up tasks after expiry.
- Company-scoped ERP project, material, billing, labour, contract, finance, and engineer management.

## Future Improvements

- Replace CRM localStorage-only auth with signed tokens and backend middleware.
- Move hardcoded frontend fallback secrets/service IDs into environment-only configuration.
- Reduce verbose production logging in ERP controllers.
- Replace legacy webhook internal localhost fetch with direct service invocation.
- Add automated tests for CRM conversion, ERP invitation, registration, trial, direct purchase, plan sync, expiry, and payment webhook paths.
- Add OpenAPI documentation for CRM and ERP APIs.
- Add database migration source for CRM base tables, not only merge/startup compatibility SQL.
- Standardize API response shapes across modules.
