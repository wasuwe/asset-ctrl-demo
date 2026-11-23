# Asset Ctrl

An IT asset register with a repair-ticket workflow for a factory, built with ASP.NET Web Forms (.NET Framework 4.8) and PostgreSQL.

**Demo:** https://asset-ctrl-demo.vercel.app

The demo runs entirely in the browser on made-up sample data. There is no database behind it, and changes disappear when you reload the page.

| Role | Employee ID | Password |
|---|---|---|
| Admin (IT team) | `EMP0007` | anything |
| User (department staff) | `DEMO01` | anything |

Before sign-in, the front page is a read-only list of all assets you can search and filter. Summary numbers are at `#/dashboard`. Switch between English and Thai in the top bar.

> ภาษาไทย: [ดูด้านล่าง](#ภาษาไทย)

## What it does

- Keeps track of where each device is, which Work Center owns it, its status, and who changed what and when.
- Follows a repair from start to finish: report a fault, receive the device into the repair room, a technician takes the job, repair, then return the device to where it came from.
- Imports and exports the master sheet (CSV/XLSX) and runs a monthly stock count against the register.

## Why it was rebuilt

It replaces an older in-house tool that had grown page by page over several years. That tool had security weaknesses and ran on a platform version that is no longer supported, and it had no model of a repair job, so the fixes would have touched nearly every file anyway. Rebuilding on a layered design, with a script to bring the existing data across, was the cheaper path.

The rebuild was designed around these goals:

| Area | Asset Ctrl |
|---|---|
| Data access | Parameterized queries everywhere (Dapper) |
| Passwords | Hashed with BCrypt |
| Authorization | Checked by the API on every request; CSRF token on every write |
| Repairs | Tickets: report (with a work-order number) → received → assigned → in repair / waiting for parts → done → returned to the original location automatically |
| Repair room | Scan-in / scan-out mode that works with a barcode scanner or the keyboard |
| History | Every change is logged |
| Permissions | One user can manage several Work Centers |
| Import | CSV and XLSX; admin-edited names are not overwritten |
| Language | English, switchable to Thai |
| Tests | xUnit |

.NET Framework and PostgreSQL were chosen because they match the other systems the team runs on IIS. The browser app (HTML/JS/CSS) is the same as the earlier PHP version of this rebuild, so users don't have to learn a new screen.

## Stack

- .NET Framework 4.8, C# 7.3, IIS or IIS Express
- PostgreSQL via Npgsql and Dapper
- BCrypt.Net, Newtonsoft.Json, a small built-in Excel reader/writer
- Frontend: single-page app in plain JavaScript, Bootstrap 5, no build step
- xUnit unit tests (no database needed)

## Architecture

```
Browser: Default.aspx + assets/js (SPA, Bootstrap 5)
   │  fetch JSON, session cookie + X-CSRF-Token
   ▼
api.ashx?r=<route> → Api/Kernel → Api/Controllers → Services → Repositories (Dapper) → PostgreSQL
```

If the API can't reach the database it answers `db_unavailable`, and the browser switches to the sample data in `assets/js/demo-api.js`.

## Demo on Vercel

Vercel can't run .NET Framework, so only the frontend is deployed.

- `tools/build-demo.js` turns `Default.aspx` into `dist/index.html`, copies `assets/`, and writes an `api-demo.json` that answers `db_unavailable`.
- `vercel.json` rewrites every `/api.ashx` request to that file, so the page starts in demo mode.

```bash
node tools/build-demo.js
vercel deploy --prod
```

## Running locally

1. Open `AssetCtrl.sln` in Visual Studio 2022 and press F5. The site opens at http://localhost:8471/ (it works without a database, in demo mode).
2. Copy `AssetCtrl.Web/ConnectionStrings.config.example` to `ConnectionStrings.config` and fill in the database settings.
3. Run `AssetCtrl.Setup` to create the tables and the first admin.

More (in Thai): [Overview](docs/00-overview.md) · [Setup and run](docs/01-setup-and-run.md) · [Porting from PHP](docs/02-porting.md)

---

## ภาษาไทย

ทะเบียนอุปกรณ์ IT และงานซ่อมของโรงงาน เขียนด้วย ASP.NET Web Forms (.NET Framework 4.8) และ PostgreSQL

Demo ใช้ข้อมูลตัวอย่างที่สร้างขึ้นเอง ไม่มีฐานข้อมูลอยู่เบื้องหลัง สิ่งที่แก้จะหายเมื่อรีเฟรชหน้า บัญชีทดลองดูตารางด้านบน (รหัสผ่านใส่อะไรก็ได้)

**ระบบทำอะไร**
- เก็บว่าอุปกรณ์แต่ละเครื่องอยู่ที่ไหน เป็นของ Work Center ไหน สถานะอะไร และใครแก้อะไรไปเมื่อไหร่
- ติดตามงานซ่อม ตั้งแต่แจ้งเสีย รับเครื่องเข้าห้องซ่อม ช่างรับงาน ซ่อมเสร็จ จนส่งเครื่องกลับที่เดิม
- นำเข้าและส่งออก Master sheet (CSV/XLSX) และตรวจนับอุปกรณ์รายเดือน

**ทำไมเขียนใหม่**
ระบบเดิมมีปัญหาด้านความปลอดภัยหลายจุด รันบนแพลตฟอร์มเวอร์ชันที่หมดการสนับสนุนแล้ว และไม่มีระบบงานซ่อม การไล่แก้ต้องแตะแทบทุกไฟล์อยู่ดี จึงเลือกออกแบบใหม่ให้ใช้ parameterized query ทุกคิวรี เข้ารหัสรหัสผ่านด้วย BCrypt ตรวจสิทธิ์ฝั่ง API ทุก request มี CSRF token และบันทึกประวัติทุกการแก้ไข แล้วใช้สคริปต์ย้ายข้อมูลเดิมเข้ามา
