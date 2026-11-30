# Porting notes: PHP + MySQL → .NET Framework 4.8 Web Forms + PostgreSQL

Asset Ctrl started as `asset_ctrl_v2`, a PHP + MySQL app. This version keeps the browser app (`index.html` + `assets/js`) unchanged; the only frontend change is that `core.js` calls `api.ashx` instead of `api.php`. Because of that, every API route returns **the same JSON** as the PHP version, and the backend was ported file by file with the same structure, names (PascalCase methods) and behaviour rather than redesigned.

## Layout

| PHP | C# |
|---|---|
| `app/Core/*` | `AssetCtrl.Web/Core/*` (namespace `AssetCtrl.Core`) |
| `app/Api/ApiController.php`, `Kernel.php`, `Meta.php`, routes | `AssetCtrl.Web/Api/*` (`AssetCtrl.Api`) |
| `app/Api/Controllers/X.php` | `AssetCtrl.Web/Api/Controllers/X.cs` (`AssetCtrl.Api.Controllers`) |
| `app/Repositories/X.php` | `AssetCtrl.Web/Repositories/X.cs` (`AssetCtrl.Repositories`) |
| `app/Services/X.php` | `AssetCtrl.Web/Services/X.cs` (`AssetCtrl.Services`) |
| `app/Models/X.php` | `AssetCtrl.Web/Models/*` (`AssetCtrl.Models`) |

The PHP app's server-rendered pages (`app/Controllers/*`, `views/*`) were not used by the API and were not ported. The project is an old-style csproj, so each `.cs` file is listed with `<Compile Include="..." />`.

## Core types

A small set of helpers lets the C# code read almost line for line like the PHP it came from:

- **`Row`** (`Core/Row.cs`): an ordered `Dictionary<string, object>` standing in for a PHP associative array. Helpers: `Str(k)`, `Int(k)`, `Long(k)`, `Empty(k)` (PHP `empty`), `IsNull(k)`, `Get(k, def)`, `Set(k, v)`, `Copy()`.
- **`Php`**: equivalents of the PHP helpers the app relied on: `ToStr`, `ToInt`, `ToLong`, `IsNumeric`, `IsEmpty`, `CleanText` (`clean_text`), `CleanCode` (`clean_code`), `MbLen`, `MbLeft`, `NumberFormat`, `RandomToken`.
- **`Database`** (`Core/Database.cs`), built on Dapper + Npgsql: `All`, `One`, `Value` (string or null), `Column` (`List<string>`), `Pairs` (`Row`), `Execute`, `Insert` (returns the id via `RETURNING id`), `InsertMany`, `Update`, `Transaction(() => ...)`, plus static `InClause`, `Now()` (`"yyyy-MM-dd HH:mm:ss"`), `NowDate()` and `LikeEscape`.
  - Parameters are passed as `new Row { { "id", 5 }, { "q", "x" } }` with `:name` placeholders, exactly as in the PHP SQL.
  - **Every value in a returned row is a string or null**, as it was with PDO/MySQL, so JSON output matches the PHP version. Where PHP cast a value (`(int) $row['x']`), the C# code uses `row.Int("x")`; where PHP passed the raw row to JSON, the C# code passes the `Row`.
  - String parameters are sent untyped, so `'12'` works for integer columns and `'2026-01-01 00:00:00'` for timestamps. An empty string is never sent for an integer or timestamp column: PostgreSQL rejects it where MySQL accepted it, so those become null or an integer.
- **`Request`**: `Query` / `Post` / `Input` (string), `Int`, `Arr` (`List<string>`), `All()` (the POST/JSON body as a `Row`, with values that are strings, `List<object>` or `Row`), `PostUntrimmed`, `File`.
- **`Auth`**: `Check`, `User()`, `Id()`, `Role`, `Name`, `IsAdmin`, `SeesAll`, `WcIds`, `CoversWorkCenter`, `ScopeSql(p, col)`, `Can(ability)`.
- **`ApiController`** base class: `Respond(data)`, `Ok(message, data)`, `Fail(errors|error, status)`, `NotFound`, `Forbidden`, `Paged(rows, pager)`, static `Pager(p)`, `RequireLogin` / `RequireAdmin` / `RequireAbility`, and the fields `App`, `Request`, `Db`, `Auth`, `Route`.
  - `Respond`, `Ok` and `Fail` end the action by throwing `ResponseSentException`, mirroring PHP's `exit`, so code after them does not run.
  - Controllers override `Before()`; actions are `public void Index()` and so on (the PHP name with the first letter upper-cased).
- **Exceptions:** `ValidationException(list)` → 422, `ApiException(status, msg, code)`, `Core.HttpException`.
- **`Lang.T(text, vars)`** translates; messages passed to `Ok` / `Fail` are translated automatically, so source messages stay in English.
- **`Paginator(total, perPage, page)`** with `.Total`, `.PerPage`, `.Page`, `.Pages`, `.Offset()`, `.From()`, `.To()`. Repository `Search(...)` methods return `Row { rows: List<Row>, pager: Paginator }`.

## Keeping the JSON identical

| PHP | C# |
|---|---|
| `array('a' => 1)` | `new Row { { "a", 1 } }` |
| a PHP list | `List<...>` |
| `(object) $arr` (forces `{}` when empty) | a `Row`, which always serialises as an object |
| `(int)` / `(bool)` casts in a response | C# `int` / `bool`; uncast database values stay strings |
| `array_values`, `array_map('intval', ...)` | `List<int>` etc. |
| float results such as `round(x, 1)` | `double` |

## MySQL → PostgreSQL differences

The schema is in `AssetCtrl.Web/Database/schema.pg.sql`. The SQL changes that came up during the port:

| MySQL | PostgreSQL | Note |
|---|---|---|
| `IFNULL(a, b)` | `COALESCE(a, b)` | `CONCAT`, `TRIM`, `LIMIT/OFFSET` work as is; no backticks |
| `SUM(cond)` | `SUM(CASE WHEN cond THEN 1 ELSE 0 END)` | A bare boolean in `SELECT` comes back as `"1"` / `"0"`, which matches |
| `CAST(x AS SIGNED)` | `CAST(x AS BIGINT)` | `::` casts are avoided because they clash with `:name` parameters |
| `NOW()`, `DATE_SUB(NOW(), INTERVAL n DAY)`, `CURDATE()` | parameters computed in C# (`Database.NowDate().AddDays(-n)`, `.Date`) | The app time zone is set in `Web.config`, so "now" is the same everywhere |
| `TIMESTAMPDIFF(MINUTE, a, b)` | `FLOOR(EXTRACT(EPOCH FROM (b - a)) / 60)` | `/ 3600` for hours, `/ 86400` for days |
| `DATE(x)`, `DATE_FORMAT(x, '%Y-%m')` | `CAST(x AS DATE)`, `to_char(x, 'YYYY-MM')` | |
| `GROUP_CONCAT(DISTINCT x ORDER BY x SEPARATOR ', ')` | `string_agg(DISTINCT x, ', ' ORDER BY x)` | |
| `LIKE` for text search | `ILIKE` | MySQL's collation was case-insensitive; equality on codes stays `=` because codes are upper-cased |
| `INSERT IGNORE`, `ON DUPLICATE KEY UPDATE` | `ON CONFLICT DO NOTHING`, `ON CONFLICT (cols) DO UPDATE SET ...` | |
| `lastInsertId()` | `Db.Insert(...)` returns the id | via `RETURNING id` |

Other behaviour differences:

- PostgreSQL does not allow output column aliases inside expressions in `ORDER BY` / `WHERE` / `HAVING` (`ORDER BY queue_no IS NULL` fails). Those queries are wrapped: `SELECT * FROM (...) x ORDER BY (x.queue_no IS NULL), x.queue_no` (see `TicketRepository.Wrapped`). A plain `ORDER BY alias` is fine.
- `GROUP BY` lists every non-aggregated column unless grouping by the table's primary key.
- `int / int` truncates in PostgreSQL, where MySQL returned a decimal, so fractions use `CAST(x AS NUMERIC) / y`.
- Boolean flags stay `SMALLINT` 0/1 as before, so `is_active = 1` still works.

## Build check

The project builds from the command line with MSBuild from Visual Studio 2022:

```
"C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" AssetCtrl.Web\AssetCtrl.Web.csproj -p:Configuration=Debug -v:minimal -nologo -clp:ErrorsOnly
```

Unit tests (xUnit, no database needed) are described in [01-setup-and-run.md](01-setup-and-run.md).
