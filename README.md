# EduBoost

> **Identify slow learners early for remedial teaching and capacity building with VARK-matched innovative methods and 24/7 AI assistance.**

[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-MVC%20%2B%20Identity-512BD4)](https://learn.microsoft.com/aspnet/core/)
[![EF Core](https://img.shields.io/badge/EF%20Core-SQL%20Server%20LocalDB-CC2927)](https://learn.microsoft.com/ef/core/)
[![Swagger](https://img.shields.io/badge/OpenAPI-Swagger%20UI-85EA2D?logo=swagger&logoColor=black)](https://swagger.io/)
[![AI](https://img.shields.io/badge/AI-Google%20Gemini%20%7C%20Claude-4285F4?logo=googlegemini&logoColor=white)](https://ai.google.dev/)

EduBoost is an **ASP.NET Core 10 MVC** learning analytics and early intervention platform built with **Entity Framework Core**, **SQL Server LocalDB**, **ASP.NET Core Identity**, **OpenAPI/Swagger**, and **Google Gemini / Anthropic Claude** AI integrations. Educators record student attendance and assessment marks; EduBoost computes a weighted risk score, flags slow learners, maps VARK cognitive learning styles, recommends innovative teaching methods, provides a **24/7 AI Teaching Assistant chatbot**, and generates personalized **4-week remedial action plans**.

> 📖 For deep-dive architecture diagrams, service internals, and teacher/admin guides, see [DOCUMENTATION.md](DOCUMENTATION.md) or visit `/Documentation` inside the running application.

---

## Table of Contents

- [Key Features](#key-features)
- [Slow-Learner Risk Engine](#slow-learner-risk-engine)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Demo Accounts](#demo-accounts)
- [AI & OAuth Configuration (Optional)](#ai--oauth-configuration-optional)
- [REST API Quick Reference](#rest-api-quick-reference)
- [Database & Unit Tests](#database--unit-tests)
- [Project Structure](#project-structure)

---

## Key Features

- **Weighted Slow-Learner Detection (`Services/SlowLearnerService.cs`)**: Automatically evaluates assessment averages, attendance, and longitudinal score trends to compute a `0–100` risk score and flag students needing intervention.
- **24/7 AI Teaching Assistant Chatbot (`Services/GeminiChatService.cs`)**: Floating bottom-right widget (`_ChatbotWidget.cshtml`, `chatbot.js`) backed by `/api/chatbot/message` using a resilient 3-tier pipeline:
  1. **Instant Engine** (`< 20ms`, offline): Handles frequent EduBoost & pedagogical queries locally (`eduboost-instant-engine`).
  2. **Live Google Gemini API**: Uses `gemini-3.5-flash-lite` with a 6-second timeout, last 4 conversation turns, and a 3-minute cached school stats context.
  3. **Pedagogical Fallback**: Guarantees structured, actionable guidance even without external connectivity (`edu-fast-fallback`).
- **AI 4-Week Remedial Plan Generator (`Services/AiPlanService.cs`)**: Generates personalized 4-week recovery plans tailored to each student's subject score, attendance, and VARK modality (**Google Gemini** primary → **Anthropic Claude** secondary → **deterministic VARK fallback**).
- **VARK Learning Style Diagnostic & Innovative Methods**: Interactive 4-question VARK quiz (`Visual`, `Auditory`, `Reading`, `Kinesthetic`) plus a curated catalog of innovative classroom interventions (Color-Coded Anchor Charts, Tactile 3D Models, Learning Stations, Socratic Circles, Cornell Notes, etc.).
- **Students, Assessments & Progress Logs**: Searchable student roster, percentage-validated assessment entry, weekly post-intervention `ProgressLog` tracking (`ScoreAfter`), and plan completion lifecycle.
- **Executive Dashboard & Dual Theme UI**: Default `/Dashboard` with KPI cards and Chart.js visualizations, `/Home/Index` landing showcase, persistent Light/Dark themes (`localStorage`), collapsible sidebar, and live topbar notifications (`/api/notifications`).
- **Role-Based Auth & Google OAuth**: Split-card Login/Register pages (`_AuthLayout.cshtml`), simulated social SSO modal, optional live Google Cloud OAuth, and device/URL avatar uploads.
- **SQL Reporting & Export**: Native SQL Server view `vw_StudentPerformance` and stored procedure `sp_GetSlowLearners` (`Data/Sql/ReportingObjects.sql`), CSV export (`/SlowLearners/ExportCsv`), and JSON SP endpoint (`/SlowLearners/FromStoredProcedure`).
- **In-App Documentation & Swagger UI**: Built-in documentation hub at `/Documentation` and interactive OpenAPI docs at `/swagger`.

---

## Slow-Learner Risk Engine

Implemented in [`Services/SlowLearnerService.cs`](Services/SlowLearnerService.cs) (`ApplyRiskCalculation`):

```text
RiskScore = Clamp(
    (100 - AverageScore)      * 0.60 +
    (100 - AttendancePercent) * 0.25 +
    Max(0, -(Last - First))   * 0.15,
    0, 100
)
```

- **No-Assessment Baseline**: If no assessments are recorded yet, `RiskScore = Clamp((100 - AttendancePercent) * 0.25, 0, 100)`.
- **Flagging Rule**: A student is flagged as a slow learner (`IsSlowLearner = true`) when **`AverageScore < 40%`** OR **`RiskScore >= 45`** (for zero assessments, `RiskScore >= 45`).

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Framework** | ASP.NET Core 10 MVC & Razor Pages (`.NET 10`) |
| **ORM & Database** | Entity Framework Core 10, SQL Server LocalDB (`EduBoostDb`) |
| **Authentication** | ASP.NET Core Identity (Roles: `Admin`, `Teacher`) + Optional Google OAuth |
| **AI Integrations** | Google Gemini API (`gemini-3.5-flash-lite`), Anthropic Claude API (`claude-sonnet-4-5`) |
| **API Docs** | Swashbuckle / OpenAPI (`/swagger`) |
| **Frontend** | Bootstrap, jQuery, Chart.js, Custom Light/Dark Theme CSS & Floating Chatbot JS |
| **Testing** | xUnit (`tests/EduBoost.Tests`) |

---

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- **SQL Server LocalDB** (`(localdb)\MSSQLLocalDB`, included with Visual Studio)
- Visual Studio 2022/2026 (with **ASP.NET and web development** workload) or VS Code

---

## Getting Started

1. **Clone the repository**

   ```powershell
   git clone https://github.com/AryanRaj108/EduBoost.git
   cd EduBoost
   ```

2. **Run the application**

   Open `EduBoost.slnx` in Visual Studio and press **F5**, or run from the terminal:

   ```powershell
   dotnet run
   ```

   By default, the app launches at `http://localhost:5168` (or `https://localhost:7006;http://localhost:5168` for the `https` profile).

3. **Automatic First-Run Setup**

   On startup, `Program.cs` automatically:
   - Creates/migrates the `EduBoostDb` LocalDB database (`db.Database.MigrateAsync()`).
   - Seeds the `Admin` and `Teacher` roles, 10 demo students, 3 subjects, assessments, 7 VARK innovative methods, 5 remedial plans, and progress logs (`DbSeeder`).
   - Runs slow-learner detection so the dashboard is populated immediately.

---

## Demo Accounts

In the `Development` environment, two demo accounts are seeded automatically:

| Role | Email | Password | Permissions |
| --- | --- | --- | --- |
| **Admin** | `admin@eduboost.local` | `Admin@123` | Full access including `/Subjects` administration and Admin-only method management |
| **Teacher** | `teacher@eduboost.local` | `Teacher@123` | Students, Assessments, Slow Learners, Remedial Plans, Dashboard, and AI Assistant |

New self-registered accounts automatically receive the **Teacher** role.

---

## AI & OAuth Configuration (Optional)

Configure Google Gemini (Chatbot + Remedial Plans), Anthropic Claude (Secondary Remedial Plan provider), and/or Google OAuth via `appsettings.json`, environment variables, or `dotnet user-secrets`:

```powershell
dotnet user-secrets set "Gemini:ApiKey" "YOUR-GEMINI-API-KEY"
dotnet user-secrets set "Ai:ApiKey" "sk-ant-..."
dotnet user-secrets set "Authentication:Google:ClientId" "YOUR-CLIENT-ID.apps.googleusercontent.com"
dotnet user-secrets set "Authentication:Google:ClientSecret" "YOUR-CLIENT-SECRET"
```

Equivalent `appsettings.json` structure:

```json
"Gemini": {
  "ApiKey": "YOUR-GEMINI-API-KEY",
  "Model": "gemini-3.5-flash-lite",
  "FallbackModel": "gemini-3.5-flash"
},
"Ai": {
  "ApiKey": "sk-ant-...",
  "Model": "claude-sonnet-4-5"
},
"Authentication": {
  "Google": {
    "ClientId": "",
    "ClientSecret": ""
  }
}
```

> **Offline Ready:** Without external API keys, `GeminiChatService` (instant engine + pedagogical fallback) and `AiPlanService` (deterministic VARK fallback) continue working offline.

---

## REST API Quick Reference

Interactive documentation is available at `http://localhost:5168/swagger`.

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/api/students` | Required | List all students (`StudentDto`) |
| `GET` | `/api/students/slow` | Required | List flagged slow learners ordered by `RiskScore` |
| `GET` | `/api/students/{id}` | Required | Get a single student by ID |
| `POST` | `/api/students` | Required | Enroll a new student |
| `PUT` | `/api/students/{id}` | Required | Update an existing student |
| `DELETE` | `/api/students/{id}` | Required | Delete a student and cascade related records |
| `POST` | `/api/chatbot/message` | Public / Role-aware | Send message & optional history to the 24/7 AI Assistant |
| `GET` | `/api/chatbot/status` | Public / Role-aware | Chatbot service health check & current user role |
| `GET` | `/api/notifications` | Required | Retrieve high-risk alerts, active plans & low-score warnings |
| `GET` | `/SlowLearners/FromStoredProcedure?minRisk=45` | Required | Query SQL stored procedure `sp_GetSlowLearners` |

<details>
<summary>Example API Payloads</summary>

**`POST /api/chatbot/message`**

```json
{
  "message": "How is the slow learner risk score calculated in EduBoost?",
  "history": []
}
```

**`POST /api/students`**

```json
{
  "rollNo": "S20",
  "fullName": "New Student",
  "className": "9-B",
  "parentEmail": "parent@example.com",
  "attendancePercent": 80,
  "learningStyle": "Visual"
}
```

</details>

---

## Database & Unit Tests

- **Connection String**: Configured in `appsettings.json` (`DefaultConnection` → `(localdb)\MSSQLLocalDB;Database=EduBoostDb`).
- **Migrations**: Stored in `Data/Migrations/`.
- **Reporting SQL Objects**: `Data/Sql/ReportingObjects.sql` (`vw_StudentPerformance` & `sp_GetSlowLearners`).

Run EF Core migrations manually or execute the xUnit test suite:

```powershell
# Apply database migrations
dotnet ef database update

# Run unit tests (tests/EduBoost.Tests)
dotnet test
```

To reset demo data, delete the `EduBoostDb` LocalDB database and restart the app.

---

## Project Structure

```text
EduBoost/
├── Areas/Identity/       # Split-card Login/Register pages & Manage Profile (avatar uploads)
├── Controllers/          # MVC controllers, NotificationsController & Api/ (StudentsApi, Chatbot)
├── Data/                 # ApplicationDbContext, DbSeeder, EF Migrations & SQL reporting scripts
├── Middleware/           # RequestLoggingMiddleware (HTTP timing & status logging)
├── Models/               # Domain entities, StudentPerformanceReport & API DTOs
├── Properties/           # Launch settings & service dependencies
├── Services/             # SlowLearnerService, AiPlanService, GeminiChatService & interfaces
├── ViewModels/           # DashboardViewModel
├── Views/                # Razor MVC views, Documentation Hub, _Layout, _AuthLayout & _ChatbotWidget
├── tests/EduBoost.Tests/ # xUnit tests (SlowLearnerRiskTests.cs)
├── wwwroot/              # Bootstrap, jQuery, site/home/auth/chatbot CSS & JS
├── DOCUMENTATION.md      # Full architecture, workflows, formulas & troubleshooting guide
├── EduBoost.csproj       # .NET 10 project manifest
└── EduBoost.slnx         # Visual Studio solution file
```
