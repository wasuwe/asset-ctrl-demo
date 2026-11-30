# 01 · Setup and run

## 1. Requirements

- Visual Studio 2022 (workload **ASP.NET and web development**), which includes IIS Express
- PostgreSQL (this machine uses PostgreSQL 17 on port **5433**). Optional: without it the app runs in demo mode

## 2. Database

Create the database and its user with the `postgres` account (type the password in your own terminal):

```powershell
psql -h localhost -p 5433 -U postgres -c "CREATE ROLE demo_user LOGIN PASSWORD 'demo_password'"
psql -h localhost -p 5433 -U postgres -c "CREATE DATABASE asset_ctrl_demo OWNER demo_user ENCODING 'UTF8'"
```

`demo_user` must OWN the database so it can create tables and install `pg_trgm` (used for search).
Tables are created with the Setup tool in step 4.

## 3. Connection

Edit `AssetCtrl.Web\ConnectionStrings.config` (not in git). If the file doesn't exist, the first build copies it from `ConnectionStrings.config.example`.

```xml
<add name="AssetCtrl"
     connectionString="Host=localhost;Port=5433;Database=asset_ctrl_demo;Username=demo_user;Password=...;Timezone=Asia/Bangkok;Timeout=5"
     providerName="Npgsql" />
```

`Timeout=5` waits at most 5 seconds for a connection. If it can't connect, the site switches to demo mode.

## 4. Tables, first admin and sample data (AssetCtrl.Setup)

`AssetCtrl.Setup` in the solution is a console app. It reads the connection from the same `AssetCtrl.Web\ConnectionStrings.config` as the website.

**In Visual Studio:** right-click `AssetCtrl.Setup` › **Debug › Start New Instance** to get a menu:

```
  1  Check the connection
  2  Create / update the tables
  3  Create the first admin (or reset an admin password)
  4  Load sample data (DEMO-*)
```

Run 2 → 3 (→ 4 if you want sample data), then start the website and sign in with the employee ID and password set in step 3.

**Or from the command line** (`AssetCtrl.Setup\bin\Debug\net48\AssetCtrl.Setup.exe`):

| Command | What it does |
|---|---|
| `check` | Can it connect, do the tables exist, how many users / assets / tickets, is the search index enabled |
| `schema` | Create / update tables. Safe to re-run; existing data is kept (run it after every update) |
| `admin EMP0001 --first-name First --last-name Last` | Create the first admin; asks for the password without echoing it |
| `admin EMP0001 --reset` | Set a new password for an existing account, make it a working Admin and unlock it (forgotten password or lockout) |
| `demo` | Load sample data: Work Centers D100–D300, 12 assets DEMO-*, users DEMO01 (User) and DEMO02 (technician), 30 repair tickets over the past month. Asks for the sample users' password. Can't be loaded twice |

Every command accepts `--conn "Host=...;Port=...;Database=...;Username=...;Password=..."` or `--config <file>` to use another database.

Coming from the PHP version: copy the `users` table as is. Existing passwords keep working because both use the same bcrypt format.

## 5. Run

| How | Steps |
|---|---|
| Visual Studio | Open `AssetCtrl.sln`, press **F5** (or Ctrl+F5 without debugging). Opens at http://localhost:8471/ |

To check the database connection: `AssetCtrl.Setup check`, or open http://localhost:8471/api.ashx?r=session and look for `"user"`, `"csrf"`, `"meta"`.
`db_unavailable` (503) means it can't connect yet and the site is in demo mode.

## 6. Tests

- Visual Studio: **Test › Run All Tests**
- Command line: `dotnet test AssetCtrl.Tests` (after building in Visual Studio)

Unit tests need no database. They cover the PHP-style helpers, bcrypt passwords, paging, Excel/CSV, and check that **every route has a real action** (if you add a route and forget the action, a test fails).

## 7. Adding files

`AssetCtrl.Web.csproj` lists files one by one (like the other projects). Files added through Visual Studio are added automatically.
If you create a file outside Visual Studio, right-click it and choose **Include In Project**, or the `.cs` file won't be built.

## Web.config settings

| Key | Default | Meaning |
|---|---|---|
| `AppName` / `OrgName` | Asset Ctrl / IT Section | Names shown on screen |
| `TimeZone` | `SE Asia Standard Time` | System time zone (UTC+7) |
| `Debug` | `false` | `true` shows error details in API responses. Never enable in production |
| `SessionIdleMinutes` | `240` | Idle time before the user must sign in again |
| `RepairArea` | `ICS-SETTING-ROOM` | Area assigned to a device when it is received into the repair room |
| `RoomOverdueDays` | `3` | Days in the repair room before a device is flagged "needs attention" |
| `DemoFallback` | `true` | Switch to demo mode when the database is unreachable (`false` = show the error) |
| `ImportMaxMb` | `200` | Largest import file (uploaded in 1 MB chunks) |
| `AssetTypeLabels` | empty | Type names by asset-number prefix, e.g. `PCD=PC Desktop;PCN=Notebook` |

A Release publish applies `Web.Release.config`, which turns off debug and hides error details.

Server-side Thai strings live in `App_Data/lang/th.json` (English → Thai). If you add or change strings in the PHP version's `lang/th.php`, update this file to match.

## Searching repair tickets

The search box on the repair-ticket pages does a "contains" match on ticket number, Flowlites number, asset number, title, problem and contact.
The `schema` command installs `pg_trgm` and indexes all six columns, so PostgreSQL searches the index instead of scanning the table, even with hundreds of thousands of tickets
(for search terms of 3 characters or more; shorter terms still work but scan the table).
If the database user can't install `pg_trgm`, these indexes are skipped and search still works normally. `check` reports whether they are enabled.
