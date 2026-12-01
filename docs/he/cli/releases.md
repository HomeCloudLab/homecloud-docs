# שחרורי CLI

בינארים מתפרסמים ל-bucket הציבורי `homecloud-cli` בכל git tag.

## האחרון

```text
https://homecloud-cli.so.holab.abrdns.com/releases/latest/VERSION
https://homecloud-cli.so.holab.abrdns.com/releases/latest/homecloud-linux-amd64
https://homecloud-cli.so.holab.abrdns.com/releases/latest/homecloud-darwin-arm64
https://homecloud-cli.so.holab.abrdns.com/releases/latest/homecloud-windows-amd64.exe
```

## היסטוריית גרסאות

| Version | Highlights |
|---------|------------|
| v0.3.0 | פקודות `me`, `access-keys`, `iam`, `users`; **שינוי בסדר עדיפות אישורים** (ארגומנטים/דגלים > `--profile` מפורש > מפתחות מה-env > פרופיל ברירת מחדל; מפתחות env כבר לא גוברים על `--profile`; פרופיל מפורש חסר הוא שגיאה); `configure` קובע ברירת מחדל רק אם אין או עם `--set-default`; דורש SDK 0.6.0 |
| v0.2.53 | `tasks` מלא (חיפוש/הקצאה/תגובות/תוויות/ארכיון/שיתוף) + `diagrams` list/get/create/patch; דורש SDK 0.5.21 |
| v0.2.52 | `containers scale` / `force-redeploy` / `rollback` / `deployments`; דורש SDK 0.5.20 |
| v0.2.51 | `containers` (list/create/get/delete/tasks/revisions/logs) דרך JWT → `compute.{apex}`; דורש SDK 0.5.19 |
| v0.2.50 | `secrets create` (Access Key; KEY=VALUE / `--file` אופציונלי); `so ls-buckets` דרך management SigV1 (תיקון רשימה ריקה לבאקטים בלי קידומת); דורש SDK 0.5.18 |
| v0.2.49 | `secrets get` / `put` עם `--format json\|env\|yaml`; דורש SDK 0.5.17 (`get_value` / `put_value`) |
| v0.2.48 | תיקון העלאת release ל-MinIO (URL של `mc` החזיר 410 → לקוח AIStor) |
| v0.2.47 | זהות ציבורית במספר חשבון בן 12 ספרות (`account_number`; עזרת IR / whoami דרך SDK 0.5.16) |
| v0.2.46 | תיקון smoke-test ל-Typer Click `Exit` (פרסום בינארי) |
| v0.2.45 | `domains record-update` / `record-delete` / `detach` |
| v0.2.44 | `fn logs` — pagination ב-cursor (`--limit` / `--cursor` / פילטרים); הרשימה מטא-דאטה בלבד |
| v0.2.43 | `fn logs --follow` / `fn watch` — לוגים חיים ב-SSE |
| v0.2.40 | `so sync` באקט↔באקט (`so://` → `so://`); SDK מאוחד `so.sync(source, dest)` |
| v0.2.31 | `usage list`, `billing summary/forecast/invoices`, `monitoring workspace/dashboards` |
| v0.2.30 | Managed errors (no traceback); `homecloud update` / `version --check` |
| v0.2.18 | Bidirectional `so cp` (download + upload); byte progress on single-file copy |
| v0.2.17 | Unified byte-based `so sync` progress (speed, ETA) for upload and download; fix exact single-file `so://` URI sync |
| v0.2.16 | Fix `so sync` download for keys with spaces (`Signature mismatch`) and large files (streaming) |
| v0.2.15 | `so sync` overwrites by default; `--skip` for same-size skip (breaking vs prior size-skip default) |
| v0.2.14 | Retry transient transfer errors, cache account resolution, clearer error messages |
| v0.2.13 | Parallel `so sync` / `so rm -r` (`-j` workers), HTTP connection reuse |
| v0.2.12 | Bidirectional `so sync` (upload + download), `client.so` API |
| v0.2.11 | Live progress for `so sync` / `cp` / `rm` |
| v0.2.10 | `so sync`, `so rm -r`, `so://` URIs, inline credentials |
| v0.2.8 | MQ body fix, login username, PowerShell JSON |
| v0.2.6 | First public binary release |

יומן שינויים מלא: [homecloud-cli releases](https://github.com/HomeCloudLab/homecloud-cli/releases)

## בדיקת גרסה מותקנת

```bash
homecloud version
# homecloud 0.2.30 (linux-x86_64, standalone)

homecloud version --check   # compare to latest release
homecloud update --check
homecloud update            # install latest (standalone only)
homecloud update --version 0.2.30
```
