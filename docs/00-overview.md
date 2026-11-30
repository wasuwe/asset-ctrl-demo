# Asset Ctrl (.NET)

IT asset register and repair tickets. This .NET version is a port of `asset_ctrl_v2` (PHP + MySQL) to **ASP.NET Web Forms on .NET Framework 4.8** with **PostgreSQL**.
The browser app (HTML/JS/CSS in `AssetCtrl.Web/assets`) is the same as the PHP version; only the backend changed.

## Run it

Open `AssetCtrl.sln` in Visual Studio 2022 and press **F5**. The site opens at http://localhost:8471/

Without a database the app starts in **demo mode** (sample data, nothing is saved). Sign in as Admin `EMP0007` or User `DEMO01` with any password.
How to set up a real database: [docs/01](01-setup-and-run.md)

## Documents

| # | Topic | Read when |
|---|---|---|
| [01](01-setup-and-run.md) | Database setup, running, tests, Web.config settings | Setting up a new machine / connecting a database |
| [02](02-porting.md) | PHP code compared with C#, and MySQL → PostgreSQL rules | Changing or porting more code |

## Stack

| Layer | Choice |
|---|---|
| Runtime | .NET Framework 4.8, C# 7.3, IIS / IIS Express |
| Frontend | `Default.aspx` serves an empty page + the SPA from the PHP version (Bootstrap 5) |
| API | A single `api.ashx?r=<route>`; routes and JSON match `api.php` |
| Database | PostgreSQL, Npgsql 4.1, Dapper |
| Other | BCrypt.Net (same hash format as PHP `password_hash`), Newtonsoft.Json, built-in Excel reader/writer (no library) |
| Tests | xUnit (unit tests need no database) |

## Layout

```
AssetCtrl.sln
AssetCtrl.Web/
├─ Default.aspx           empty page that loads all of assets/js
├─ api.ashx               entry point for every API route
├─ Api/
│  ├─ Kernel.cs           receives the request, checks CSRF, calls the controller, turns errors into JSON (db_unavailable → demo mode)
│  ├─ Routes.cs           all routes (action names match the PHP version)
│  └─ Controllers/        13 controllers, one per PHP controller
├─ Services/              business rules, Excel import/export, audit, repair tickets
├─ Repositories/          SQL (Dapper)
├─ Models/
├─ Core/                  Database, Session (app_sessions table), Auth, Csrf, Lang, AppConfig, PHP-style helpers
├─ Database/schema.pg.sql all tables
├─ App_Data/lang/th.json  server-side Thai strings (generated from lang/th.php)
├─ assets/                frontend (same as asset_ctrl_v2/public/assets)
├─ Web.config             app settings
└─ ConnectionStrings.config(.example)   database connection (the real file is not in git)
AssetCtrl.Setup/           setup tool: create tables, first admin, sample data (docs/01 step 4)
AssetCtrl.Tests/Unit/     PHP-style helpers, passwords, paging, every route has an action, Excel/CSV
docs/
```

## Status

Every route from the PHP version has been ported and the solution builds. Demo mode kicks in when the database is unreachable.
Tested against PostgreSQL 17 on every page: sign-in, repair tickets (search / date filter / bulk actions), repair room, dashboard,
assets (add / edit / bulk edit / export), import (whole file and chunked upload), audit, master data, Work Centers, users, change history.
