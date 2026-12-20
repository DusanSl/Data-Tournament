## Data Tournament

**Data Tournament** is a professional tournament management system built with **ASP.NET Core 10.0**. The application provides a comprehensive solution for managing football clubs, match results, dynamic group standings, and tournament brackets.

**Author:** [Dušan Slankamenac](https://dusan-slankamenac.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/dusan-slankamenac/)

### Tech Stack

| Layer | Technologies |
| --- | --- |
| **Backend** | .NET 10.0 (C#) |
| **Architecture** | **MVC** with BLL and DAL layers |
| **Database** | MSSQL Server with **Entity Framework Core** |
| **Frontend** | **Razor Pages, Bootstrap 5, CSS3 Animations & HTML** |
| **Authentication** | **ASP.NET Core Identity** with custom User model & role-based authorization |
| **Version Control** | Git & GitHub |

### Key Features

* **N-Tier Architecture:** Ensures a clean separation of concerns, making the codebase highly maintainable and testable.
* **Automated Standings:** Real-time calculation of points, goal difference (GD), and ranking based on match inputs.
* **Responsive UI/UX:** Modern tournament tables featuring **CSS3 entry animations** and smooth transition effects.
* **Admin Dashboard:** Full **CRUD** capabilities for managing Players, Clubs, Users, Managers, Sponsors, Tournaments and Matches.
* **Role-Based Security (RBAC):** Custom access control ensuring only authorized personnel (Admin) can modify sensitive data.
* **Data Integrity:** Robust validation logic to prevent inconsistent match results or duplicate entries.

### Project Architecture

To ensure enterprise-grade scalability, the project is structured into three distinct layers:

1. **MVC (Model, View & Controller) :** Handles the UI logic, Razor Pages, and Controller-to-View communication.
2. **BLL (Business Logic Layer):** Has the core services (ex. `TurnirService`) and interfaces that calculate standings and enforce tournament rules.
3. **DAL (Data Access Layer):** Manages the `DbContext`, migrations, and the overall data in the web application.

### Visuals (Screenshots)

### 1. Standings pages

#### Group Phase Standings
![Group Standings](screenshots/GroupPhase.jpg)

#### Knockout Phase Bracket
![Knockout_Standings](screenshots/KnockoutPhase.jpg)

#### 2. Tournament Management

Intuitive card-based UI for browsing different seasons and active competitions.
#### Admin Page 
![Admin_Page](screenshots/AdminPage.jpg)

### Development Insights

Building this system involved a deep dive into **relational database management** and the application of **Clean Code** principles. 
Moving from a monolithic approach to an **N-Tier structure** significantly improved the modularity of the code, allowing for independent updates to the UI or business logic without affecting the data layer.

### Scalability Considerations

* **Extra stats:** Integration of **extra individual details** for players (numbers of goals scored, assists, yellow/red cards etc.)
* **Tie-Breaker Logic:** Advanced **Head-to-Head (H2H)** calculation for complex group scenarios.
* **Internationalization (i18n):** Full localization support for **Serbian** (Cyrillic/Latin) and **English**.
* **Two-Leg Knockout System:** Support for **home/away** aggregate scoring in the knockout phases.

### Getting Started

1. **Clone the repository:**
```bash
git clone https://github.com/DusanSl/Data-Tournament

```

2. **Configure the Database:**
Keep credentials out of `appsettings.json` — provide the connection string via User Secrets (local development) or an environment variable / `appsettings.Production.json` (deployed):
```powershell
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your-connection-string>" --project "src/Fudbalski turnir.MVC/FudbalskiTurnir.MVC.csproj"
```
Then apply migrations, either with `Update-Database` in the Package Manager Console or:
```powershell
dotnet ef database update --project "src/Fudbalski turnir.DAL/FudbalskiTurnir.DAL.csproj" --startup-project "src/Fudbalski turnir.MVC/FudbalskiTurnir.MVC.csproj"
```

3. **Run the App:**
Press **F5** in Visual Studio or use the CLI:
```bash
dotnet run

```

### Configuration & Security
Deployment-sensitive switches live in configuration and are **off by default** in `appsettings.json`, enabled in `appsettings.Development.json`:

| Setting | Default (Production) | Purpose |
| :--- | :--- | :--- |
| `Database:MigrateOnStartup` | `false` | Apply EF migrations automatically at startup. For production run `dotnet ef database update` against the target database before deploying. |
| `Database:SeedDemoUsers` | `false` | Create the demo accounts (`admin@football.com`, `marko.markovic@gmail.com`) below. |
| `Identity:EnableRegistration` | `false` | Allow public self-registration (`/Identity/Account/Register` returns 404 and the links are hidden when disabled). |

Built-in protections: account lockout (5 failed attempts → 15 min lock), per-IP rate limiting on sign-in/registration (10 requests/min → `429`), `Secure`/`HttpOnly` auth and antiforgery cookies, HTTPS redirection + HSTS in production, and baseline security headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, minimal CSP).

For a production deployment provide `ConnectionStrings:DefaultConnection` via `appsettings.Production.json` (git-ignored) or the `ConnectionStrings__DefaultConnection` environment variable, and never reuse the demo credentials below.

### Demo (Development only)
When `Database:SeedDemoUsers` is enabled (Development), these credentials are seeded for testing the administrative features:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Administrator** | `admin@football.com` | `Admin123!` |
| **User** | `marko.markovic@gmail.com` | `User123!` |

Change or remove these accounts before exposing any environment publicly.

## License

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](http://creativecommons.org/licenses/by-nc-sa/4.0/)

This work is licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-nc-sa/4.0/).

Full license: [LICENSE](LICENSE.txt) | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

**What this means:**

- **Share** - You can view and fork this repository
- **Adapt** - You can modify the code for educational purposes
- **Attribution** - You must give appropriate credit and link to this repository
- **NonCommercial** - You may not use this work for commercial purposes without permission
- **ShareAlike** - Modified versions must use the same license

**Copyright © 2026 Dušan Slankamenac**

For commercial licensing inquiries: [dusanslankamenac8@gmail.com]
