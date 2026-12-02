# פקודות CLI

מפת פקודות מלאה לבינארי `homecloud`.

## Meta

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud version` | — | גרסה (`--check` לעדכונים) |
| `homecloud update` | — | התקנת שחרור standalone חדש יותר |
| `homecloud install` / `uninstall` | — | מתקינים עזר כשרלוונטי |

## תצורה והתחברות

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud configure` | — | פרופיל Access Key אינטראקטיבי (`--set-default` לקביעת ברירת מחדל) |
| `homecloud configure import` | — | ייבוא JSON של אישורים |
| `homecloud config show` | — | הצגת תצורה פעילה |
| `homecloud login` | — | JWT קונסול (`--browser` ל-passkeys) |

## זהות והרשאות (CLI 0.3.0+)

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud me whoami` / `me permissions` / `me context` | JWT או מפתח קשור למשתמש | זהות, הרשאות אפקטיביות והקשר |
| `homecloud me` | JWT (עם Access Key בלבד — חוזר ל-`whoami`) | פרופיל משתמש |
| `homecloud me mfa` / `me devices list\|revoke` / `me update` | JWT בלבד | מצב MFA, מכשירים מחוברים, הגדרות |
| `homecloud access-keys list\|create\|delete\|rotate` | JWT או מפתח קשור למשתמש | ניהול Access Keys (הסוד מוצג פעם אחת) |
| `homecloud iam policies\|roles\|groups\|attachments …` | JWT או מפתח קשור למשתמש | ניהול IAM (`iam.read` / `iam.manage`) |
| `homecloud iam service-accounts list\|get` | JWT או מפתח קשור למשתמש | חשבונות שירות (קריאה בלבד) |
| `homecloud iam simulate\|permissions\|registry` | JWT או מפתח קשור למשתמש | סימולטור מדיניות, הרשאות אפקטיביות, רישום פעולות |
| `homecloud users list\|create\|update\|delete` | JWT או מפתח קשור למשתמש | משתמשי IAM בחשבון |
| `homecloud users members list\|invite\|update\|remove` | JWT או מפתח קשור למשתמש | חברים והזמנות |

פרטים: [me, access-keys, iam, users](identity.md). סדר עדיפות אישורים: [אימות](../authentication.md).

## פעולות, ביקורת ומכסות (CLI 0.3.0+)

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud operations get <id>` | JWT או מפתח קשור למשתמש | סטטוס, התקדמות ושגיאות של פעולה אסינכרונית (`resources.read`) |
| `homecloud audit list` | JWT או מפתח קשור למשתמש | יומן ביקורת עם `--limit`, `--action`, `--resource-type`, `--user-id` (`audit.read`) |
| `homecloud quotas list` | JWT או מפתח קשור למשתמש | מגבלות מכסה וניצולת בחשבון |

## עזרי MCP

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud mcp env` | סשן קונסול | ייצוא `HC_ACCESS_TOKEN` ל-Cursor / Claude Code (`--shell`, `--persist`) |
| `homecloud mcp token` | Access Key של משתמש | המרת מפתח SigV1 ל-JWT קצר־חיים (~שעה) ל-Remote MCP |
| `homecloud mcp print-token` | סשן קונסול | הדפסת Console JWT ל-stdout |

מדריך הגדרה: [הגדרת MCP](../../mcp/setup.md).

## חשבונות ואפליקציות

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud accounts list` | JWT | רשימת חשבונות |
| `homecloud accounts switch` | JWT | החלפת חשבון פעיל |
| `homecloud apps list` | JWT | רשימת אפליקציות |

## תורים (ניהול) ו-MQ (data plane)

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud queues list` | Access Key (SigV1) או JWT | רשימת תורים (`--live` לעומקים) |
| `homecloud queues get` | Access Key (SigV1) או JWT | פרטי תור |
| `homecloud queues create` | Access Key (SigV1) או JWT | יצירת תור (`resources.create`) |
| `homecloud queues update` | Access Key (SigV1) או JWT | עדכון visibility, retention ו-DLQ (`resources.update`) |
| `homecloud queues delete` | Access Key (SigV1) או JWT | מחיקת תור (`resources.delete`, `--yes`) |
| `homecloud mq send` | Access Key | פרסום הודעה/הודעות |
| `homecloud mq receive` | Access Key | קבלת הודעות |
| `homecloud mq delete` | Access Key | מחיקה לפי sequence |
| `homecloud mq purge` | Access Key | ניקוי תור |
| `homecloud mq receive-dlq` | Access Key | קריאת DLQ |
| `homecloud mq delete-dlq` | Access Key | מחיקת הודעת DLQ |
| `homecloud mq purge-dlq` | Access Key | ניקוי DLQ |

## Secrets

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud secrets list` | Access Key (SigV1) או JWT | רשימת מטא־דאטה של סודות (ללא ערכים; `secrets.read`) |
| `homecloud secrets describe` | Access Key (SigV1) או JWT | מטא־דאטה של סוד: גרסה, שמות מפתחות וגודל (`secrets.read`) |
| `homecloud secrets create` | Access Key (SigV1) או JWT | יצירת סוד (אופציונלית עם ערכים ראשוניים) |
| `homecloud secrets delete` | Access Key (SigV1) או JWT | מחיקת סוד וכל גרסאותיו (`secrets.delete`, `--yes`) |
| `homecloud secrets get` | Access Key | שליפת ערכים (`--format json\|env\|yaml`) |
| `homecloud secrets put` | Access Key | החלפת כל מפת הערכים (`--merge` לעדכון חלקי) |
| `homecloud secrets set` | Access Key | הוספה/עדכון זוגות `KEY=VALUE` |

פרטים: [secrets](secrets.md), [mq](mq.md).

## Object storage (`so`)

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud so ls-buckets` | JWT | רשימת buckets |
| `homecloud so ls` | Access Key | רשימת אובייקטים |
| `homecloud so cp` | Access Key | העתקת קובץ אחד מקומי ↔ SO |
| `homecloud so sync` | Access Key | סנכרון תיקייה ↔ prefix |
| `homecloud so rm` | Access Key | מחיקת אובייקט / prefix |

פרטים: [so](so.md).

## Functions (`fn`)

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud fn list` | session / key as configured | רשימת פונקציות |
| `homecloud fn get` | JWT או Access Key | פרטי פונקציה (runtime, handler, מגבלות, גרסה אחרונה) |
| `homecloud fn versions list` | JWT או Access Key | רשימת גרסאות פרוסות (`function.read`) |
| `homecloud fn invoke` | Access Key (HMAC) | Invoke עם מטען JSON דרך Function URL |
| `homecloud fn url` | JWT | הצגה / ניהול מידע Function URL |
| `homecloud fn logs` | JWT | שליפת לוגים (`--follow` ל-SSE חי) |
| `homecloud fn watch` | JWT | המתנה להרצה הבאה וסטרימינג SSE חי |

פרטים: [fn](fn.md).

## Containers

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud containers list` | JWT | רשימת שירותי containers |
| `homecloud containers create` | JWT | יצירת שירות (`--image`, `--region`, …) |
| `homecloud containers get` | JWT | פרטי שירות |
| `homecloud containers tasks` | JWT | רשימת Tasks לשירות |
| `homecloud containers revisions` | JWT | רשימת Revisions |
| `homecloud containers logs` | JWT | לוגים שמורים של Task |
| `homecloud containers delete` | JWT | מחיקת שירות |

פרטים: [containers](containers.md). מדריך: [Containers](../../guides/containers.md).

## דומיינים

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud domains list` | JWT | רשימת דומיינים |
| `homecloud domains create` | JWT | הוספת דומיין (`--dns-mode external` או `homecloud`) |
| `homecloud domains get` | JWT | פרטי דומיין |
| `homecloud domains verify` | JWT | אימות TXT או nameservers |
| `homecloud domains attach` | JWT | חיבור hostname (`--host test` יחסי; ריק = שורש) |
| `homecloud domains detach` | JWT | ניתוק צירוף hostname |
| `homecloud domains records` | JWT | רשימת רשומות DNS של HomeCloud |
| `homecloud domains record-create` | JWT | יצירת רשומת DNS מארח |
| `homecloud domains record-update` | JWT | עדכון רשומת DNS מארח |
| `homecloud domains record-delete` | JWT | מחיקת רשומת DNS מארח |
| `homecloud domains delete` | JWT | מחיקת דומיין (קודם נתקו שירותים) |

פרטים: [domains](domains.md). מדריך: [דומיינים](../../guides/domains.md).

## משימות (Tasks)

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud tasks search` / `list` / `mine` | JWT או מפתח קשור למשתמש | חיפוש חכם (`@user`, `&label`, `due:overdue`, …) |
| `homecloud tasks get` / `activity` | JWT או מפתח קשור למשתמש | פרטי פריט / ציר דיון |
| `homecloud tasks create` / `update` / `patch` | JWT או מפתח קשור למשתמש | יצירה / עדכון (שמות משתמש, `--due` חכם) |
| `homecloud tasks assign` / `assign-me` / `comment*` / `label*` | JWT או מפתח קשור למשתמש | הקצאה, דיון, תוויות |
| `homecloud tasks archive` / `share*` / `delete` | JWT או מפתח קשור למשתמש | מחזור חיים ושיתוף |

פרטים: [tasks](tasks.md). מדריך: [משימות](../../guides/tasks.md).

## דיאגרמות

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud diagrams list` | JWT או מפתח קשור למשתמש | רשימת דיאגרמות |
| `homecloud diagrams get` | JWT או מפתח קשור למשתמש | דיאגרמה + document |
| `homecloud diagrams create` | JWT או מפתח קשור למשתמש | יצירת דיאגרמה |
| `homecloud diagrams patch` | JWT או מפתח קשור למשתמש | עדכון שם/תיאור/document |
| `homecloud diagrams delete` | JWT או מפתח קשור למשתמש | מחיקת דיאגרמה (`diagrams.delete`, `--yes`) |
| `homecloud diagrams shares list\|create\|revoke` | JWT או מפתח קשור למשתמש | ניהול קישורי שיתוף ציבוריים לדיאגרמה |

פרטים: [diagrams](diagrams.md). מדריך: [דיאגרמות](../../guides/diagrams.md).

## Image registry (`ir`)

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud ir login` | Access Key | עוזר `docker login` |
| `homecloud ir get-login-password` | Access Key | הדפסת סיסמה ל-`--password-stdin` |
| `homecloud ir repo list\|create\|get\|delete` | Access Key או JWT | ניהול מאגרי IR (`--yes` במחיקה) |
| `homecloud ir tags list` | Access Key או JWT | רשימת תגיות ו-digests |
| `homecloud ir lifecycle get\|put` | Access Key או JWT | מדיניות שמירה (`keep_last` / `protected_tags`) |
| `homecloud ir usage` | Access Key או JWT | שימוש באחסון |

פרטים: [ir](ir.md).

## Mail

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud mail mailboxes` | | רשימת תיבות דואר |
| `homecloud mail messages` | | רשימת הודעות |
| `homecloud mail get` | | פרטי הודעה |
| `homecloud mail attachment` | | הורדת קובץ מצורף |

פרטים: [mail](mail.md).

## Billing, usage, monitoring

| פקודה | Auth | תיאור |
|-------|------|-------|
| `homecloud usage list` | JWT | כמויות מטר (בלי מחיר) |
| `homecloud billing summary` | JWT | אומדן מתחילת החודש |
| `homecloud billing forecast` | JWT | תחזית (Estimate) |
| `homecloud billing invoices` | JWT | רשימת חשבוניות |
| `homecloud monitoring workspace` | JWT | סביבת Monitoring |
| `homecloud monitoring dashboards` | JWT | גרפים ברירת מחדל |

פרטים: [billing](billing.md).

## סכמת URI

```bash
homecloud so cp ./file.txt so://media/path/file.txt
homecloud so sync ./dist so://my-website/ --delete
homecloud so sync so://docs/ ./site --delete
homecloud so rm so://media/old/ --recursive
```

## פורמטי פלט

```bash
homecloud queues list --output table
homecloud mq send q --body '{}' --output json
homecloud so sync ./dist so://b/ --output json
```
