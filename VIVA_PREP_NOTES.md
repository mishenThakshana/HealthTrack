# HealthTrack — Viva Prep Notes

## 1. The 60-second answer

> HealthTrack is a personal health and fitness management web app built with ASP.NET Core MVC on .NET 10, with Entity Framework Core and SQL Server. It has three roles. **Clients** log workouts, meals and measurements, follow plans, book appointments and see progress charts. **Trainers** write plans, give feedback, manage appointments and run reports on their clients. **Admins** manage users and trainer assignments and see system usage. It uses ASP.NET Core Identity for sign-in, encrypts health free text in the database, sends email and in-app notifications from background services, and exports reports to Excel and PDF.

## 2. Tech stack and why

| Part | Choice | Why (say this) |
|---|---|---|
| Web framework | ASP.NET Core MVC, .NET 10 | Clear split of Models, Views, Controllers; built-in DI, validation and security |
| UI | Razor views, Bootstrap, jQuery validation | Server-rendered, so no separate front-end app or public API to secure |
| ORM | EF Core 10, code first | C# models generate the schema; migrations version it; LINQ queries are parameterised |
| Database | SQL Server 2022 (Docker) | Relational data with foreign keys, unique indexes and check constraints |
| Auth | ASP.NET Core Identity | Password hashing, lockout, roles and tokens already tested, so I didn't write my own |
| Email | MailKit; Mailpit in development | Test emails never reach real people |
| Charts | Chart.js, served locally | Works under a strict Content Security Policy |
| Exports | ClosedXML (Excel), QuestPDF (PDF) | Generated in memory, no Office needed |

## 3. Architecture

```
Browser
   │  HTTPS, cookie + antiforgery token
   ▼
Middleware: security headers → status pages → HTTPS → routing
            → rate limiter → authentication → authorization
   ▼
Controllers ──► Services (notifications, email, export, account deletion)
   │                │
   ▼                ▼
ApplicationDbContext (EF Core) ──► SQL Server
   ▲
Background services: ReminderService, EmailSenderService ──► SMTP
```

**Folders:** `Controllers/`, `Models/` (entities and `ViewModels/`), `Views/`, `Data/` (DbContext, seeders, encryption), `Services/`, `Helpers/` (business rules), `Migrations/`, `wwwroot/`.

**Startup (`Program.cs`):** configure Data Protection keys → DbContext → Identity → cookies → antiforgery → rate limiter → MVC → services → `DbSeeder.SeedAsync` (migrate, create roles, seed admin) → middleware pipeline.

**Dependency injection lifetimes**

| Lifetime | Example | Reason |
|---|---|---|
| Scoped (per request) | `ApplicationDbContext`, `NotificationService`, `AccountDeletion` | A DbContext is not thread safe |
| Singleton | `EmailQueue` | One queue shared by all requests and the sender |
| Hosted service | `ReminderService`, `EmailSenderService` | Run in the background for the life of the app |

`ReminderService` is effectively a singleton, so it creates its own scope (`IServiceScopeFactory`) to get a DbContext. This is a likely question.

**ViewModels:** forms bind to ViewModels, not entities. This stops **over-posting** (a user adding fields such as `ClientId` to a form post).

## 4. Data model

`ApplicationUser` extends `IdentityUser` with name, gender, date of birth, notification preferences and `TrainerId`.

| Relationship | Type |
|---|---|
| Trainer → Clients (`ApplicationUser.TrainerId`) | one-to-many, self-referencing |
| User → ClientProfile / TrainerProfile / ProfilePhoto | one-to-one, cascade delete |
| TrainerProfile → TrainerQualification | one-to-many |
| WorkoutPlan → WorkoutExercise | one-to-many, cascade delete |
| DietPlan → DietMeal | one-to-many, cascade delete |
| Client → WorkoutLog, MealLog, HealthMeasurement | one-to-many |
| Appointment → Client and Trainer | two foreign keys to users |
| Appointment → AppointmentReview | one-to-one, rating check constraint 1–5 |
| User → Notification, ProgressFeedback | one-to-many |

**Design points**

- **Why `DeleteBehavior.NoAction` on many keys?** SQL Server rejects multiple cascade paths, and plans and appointments point to users twice. So `AccountDeletion` deletes child rows itself, inside a transaction.
- **Indexes:** `(ClientId, Date)` on logs and measurements; `(TrainerId, StartsAt)` and `(ClientId, StartsAt)` on appointments; unique `(UserId, Key)` on notifications so a reminder is created only once.
- **Enums stored as strings** (status, mode, meal type, day), so the database is readable.
- **BMI is not stored.** It is calculated: weight (kg) ÷ height (m)². `Ignore(x => x.Bmi)`.
- **Normalisation:** qualifications have their own table instead of a comma-separated column.
- **Profile pictures are stored in the database:** simple backup and permission checks; the trade-off is a larger database.

## 5. Security (expect the most questions here)

### Authentication
- Passwords are **hashed, never stored or encrypted**. Identity uses PBKDF2 with a per-user salt.
- Policy: 8+ characters, upper, lower, digit, 4 unique characters.
- Lockout: 5 failures → 15 minutes. Rate limit: 10 posts per minute per IP on sign-in, registration and password forms.
- Cookie: HttpOnly, SameSite=Lax, Secure outside Development, 8-hour sliding expiry.
- Security stamp checked every minute, so disabling a user or changing a role applies quickly.
- "Forgot password" shows the same message whether or not the account exists.

### Authorisation (two layers)
1. **Role:** `[Authorize(Roles = ...)]` on controllers and actions.
2. **Ownership:** every query also filters by the current user, for example `l.Id == id && l.ClientId == UserId`. Otherwise the answer is 404.

The second layer prevents **IDOR** (changing the id in the URL to read someone else's data). A trainer sees only clients whose `TrainerId` is theirs (`ClientAccess.VisibleClients`).

### Common attacks

| Attack | Defence |
|---|---|
| SQL injection | EF Core LINQ is parameterised. The one raw SQL query uses only fixed table and column names |
| XSS | Razor HTML-encodes output; CSP blocks inline scripts |
| CSRF | Antiforgery token checked on every POST (global filter) |
| Clickjacking | `X-Frame-Options: DENY`, `frame-ancestors 'none'` |
| Open redirect | `Url.IsLocalUrl` before following a return URL |
| Malicious upload | Type detected from the file's first bytes, 2 MB limit |
| Excel formula injection | Text values are written as text |
| Over-posting | ViewModels |

### Encryption at rest
- `ProtectedStringConverter` is an EF **value converter**: it encrypts on save and decrypts on read, using ASP.NET Core Data Protection (AES-256-CBC with HMACSHA256).
- Stored values start with `enc:`. Older plain rows are encrypted at startup.
- Encrypted: health conditions, measurement and workout notes, meal descriptions, appointment reason and note, feedback, notification message, review comment.
- **Not encrypted:** numbers such as weight (needed for charts and calculations). SQL Server TDE would cover them.
- Keys are in `~/.healthtrack/keys`. **Losing them makes the data unreadable.**
- You cannot search an encrypted column with SQL, because the ciphertext differs each time.

### Privacy
Privacy policy consent with timestamp, data export, account deletion (right to erasure), old notifications purged, access to client data logged.

## 6. Key flows (be able to trace each one)

### Registration
`AccountController.Register` → validate → `UserManager.CreateAsync` (hashes password) → add role → save trainer profile if a trainer → email confirmation link → sign in. Only Client and Trainer can register; the server checks this, so nobody can post "Admin".

### Appointment lifecycle

```
Client requests → Pending ──approve──► Approved ──complete──► Completed → review
                     │ └─decline──► Declined   └─cancel──► Cancelled
                     └─ start time passes → shown as "Expired" (not stored)
Reschedule by trainer/admin → Approved
```

- Rules live in `Helpers/AppointmentRules.cs`: 30/45/60/90 minutes, 06:00–21:00, up to 90 days ahead.
- **Overlap test:** `existing.Start < new.End && new.Start < existing.End`.
- A trainer is busy only with **approved** appointments, so several clients can request one slot. A client is busy with pending or approved ones.

### Logging from a plan
`PlanSchedule.ForClientAsync` picks the active plan for today (latest start date wins), matches exercises by weekday, and marks items already logged by name (workouts) or meal type and description (meals).

### Notifications
Controller saves its change → `NotificationService.NotifyAsync` → saves an in-app notification → if the email is confirmed and the preference is on, queues an email → `EmailSenderService` sends it, up to 3 tries. The request never waits for SMTP (**producer–consumer** with `System.Threading.Channels`).

### Reminders
`ReminderService` runs every 5 minutes: appointment 24 hours ahead, workout from 17:00, meals from 20:00 if nothing is logged. Each has a unique key, so it is sent once. The meal window ends at midnight, which `InWindow` handles (this was a real bug found in testing).

### Progress and reports
- Ranges: 30, 90, 180, 365 days or custom (up to 2 years).
- Charts are grouped by day, or by week for longer ranges.
- BMI uses the latest height known on that date.
- Engagement by active days per week: High ≥ 3, Medium ≥ 1, Low > 0, otherwise Inactive.
- Excel and PDF share one `ExportReport` model (`Services/ReportExport.cs`), so both formats contain the same data.
- Trainers see their own clients; admins see all.

## 7. Testing

- **46 black-box test cases** run with Playwright: registration, login, lockout, roles, dashboards, plans, logging, appointments, reports, exports, emails, encryption, CSRF, headers, rate limiting, deletion, mobile layout. All passed after the meal reminder fix.
- **Bug to talk about:** meal reminders were never sent because the 20:00 + 4 h window ends at 00:00, and the code assumed end > start.
- **There is no unit or integration test project in the repository.** Say so plainly, then say what you would add: xUnit tests for `AppointmentRules`, `Periods`, `Bmi` and `InWindow`, and `WebApplicationFactory` tests for access control.

## 8. Known weaknesses (say these before the examiner does)

| Weakness | How to improve |
|---|---|
| **After a client changes trainer, the old trainer can still view and edit the plans they made**, and the client still receives them | Deactivate or transfer plans on change; check `client.TrainerId` as well as `plan.TrainerId` |
| Two requests at the same moment could double-book a slot (check, then save) | Serializable transaction or a database-level constraint |
| Choosing a trainer needs no trainer approval, and it shares the client's history | Add a request and accept step |
| Registration reveals that an email is already used | Show a neutral message and email the owner |
| Email queue is in memory, so a restart loses unsent emails | Outbox table or a message broker |
| Appointment times use server local time | Store UTC and the user's time zone |
| Reports filter in memory; user list stops at 200 | Aggregate in SQL and add paging |
| Data Protection keys are unprotected files on one machine | Protect with a certificate or a key vault |
| Admin reports include weight change, although the user page hides client health details | Show aggregates only to admins |
| No automated tests or CI | xUnit, integration tests, GitHub Actions |

**Also check:** `README.md` says injuries and allergies are encrypted, but the model only has `HealthConditions`. Don't claim those two fields.

## 9. Likely questions and short answers

**What is MVC?** The controller handles the request, the model holds data and rules, the view renders HTML.

**Trace a request.** Middleware → routing `{controller}/{action}/{id?}` → authorisation → model binding and validation → action → EF query → view → HTML.

**Authentication vs authorisation?** Who you are vs what you may do.

**Hashing vs encryption?** Hashing is one way (passwords). Encryption is reversible with a key (health notes).

**Why cookies, not JWT?** It is a server-rendered website with no third-party API clients. Cookies can be HttpOnly and revoked through the security stamp.

**Client-side or server-side validation?** Both. The browser check is for convenience; the server check is the one that protects.

**What is a migration?** A versioned schema change generated from model changes. It runs at startup here. In production I would run it as a separate deployment step.

**What is async/await for?** The thread is freed while waiting for the database, so the server handles more requests.

**What is `Include`? What is the N+1 problem?** `Include` loads related data in the same query. N+1 is one query per row; projecting with `Select` avoids it.

**Why `AsNoTracking`?** Faster for read-only queries because EF does not track changes.

**Why only three roles?** They match the brief. A health professional role was removed; trainers with a suitable specialisation cover those consultations.

**Can an admin create another admin?** Yes, under Users. Admins cannot change their own role or disable themselves.

**What happens when an account is deleted?** Only clients can be deleted. All their data goes in one transaction. Trainers are disabled instead.

**How does disabling work?** The lockout end date is set to the maximum value and the security stamp is updated.

**How would you scale it?** Several app instances with shared keys, a distributed rate limiter, a message queue for email, and a single reminder worker.

**How does it meet data protection?** Consent, encryption, access control, export, erasure and retention. It is basic compliance, not a formal GDPR audit.

**What was hardest / what would you do differently?** Answer from your own experience. Good material: access rules across roles, the midnight reminder bug, encryption with a value converter, adding tests earlier.

## 10. Demo script (about 8 minutes)

**Before the viva**
1. `docker start sql mailpit`
2. `dotnet run --project HealthTrack -- --seed-demo` — **this drops and recreates the database**.
3. `dotnet run --project HealthTrack`, then open http://localhost:5182 (emails at http://localhost:8025).

**Accounts** (password `HealthTrack@2026`)
- Client: `kavindu.senanayake@healthtrack.local`
- Trainer: `nuwan.jayasinghe@healthtrack.local`
- Admin: `admin@healthtrack.local` / `Admin@12345`

**Order**
1. Client: dashboard → log a planned workout → Progress charts → export PDF.
2. Client: book an appointment.
3. Trainer: approve it → show the notification and the email in Mailpit → add feedback → Reports.
4. Admin: dashboard → Users → Assignments.
5. Proof of security: show `enc:` values in the database; open a trainer page as a client and get "access denied".

## 11. "Show me the code"

| Topic | File |
|---|---|
| Startup, middleware, security settings | `Program.cs` |
| Relationships, indexes, encryption list | `Data/ApplicationDbContext.cs` |
| Encryption | `Data/ProtectedStringConverter.cs` |
| Login, registration, reset | `Controllers/AccountController.cs` |
| Booking and overlap | `Controllers/AppointmentsController.cs` |
| Business rules | `Helpers/AppointmentRules.cs`, `Helpers/Periods.cs` |
| Ownership checks | `Controllers/ClientAccess.cs`, `FindAsync` in log controllers |
| Background jobs | `Services/ReminderService.cs`, `Services/EmailSenderService.cs` |
| Excel and PDF | `Services/ReportExport.cs` |
| Security headers | `Helpers/SecurityHeaders.cs` |
| Right to erasure | `Services/AccountDeletion.cs` |
