# MCP של HomeCloud (Model Context Protocol)

HomeCloud מפעילה שרת **Remote MCP** פרודקשן מעל Streamable HTTP, שמאפשר לסוכני AI (כמו Cursor, Claude Code ולקוחות MCP תואמים) לתשאל ולנהל את החשבון בצורה מאובטחת בהתאם למדיניות ה-**IAM** שלכם.

**כתובת חיה:** `https://mcp.holab.abrdns.com/mcp/` (תבנית: `https://mcp.{apex}/mcp/`)

## עיקרי הארכיטקטורה

| יכולת | פירוט |
|-------|-------|
| **פרוטוקול** | Streamable HTTP בכתובת `https://mcp.{apex}/mcp/` (ללא צורך ב-Python מקומי או התקנת חבילות) |
| **אימות (AuthN)** | OAuth 2.0 Authorization Code + PKCE (`homecloud-mcp-public`), Console JWT (`homecloud login`), או החלפת Access Key ל-JWT (`homecloud mcp token`) |
| **הרשאות (AuthZ)** | כל קריאת כלי נבדקת מול Identity (`/internal/identity/v1/access`) ומנפיקה כותרת `X-Homecloud-AuthZ-Attestation`; אם Identity לא זמין או מסרב — הקריאה **נכשלת סגור (fail-closed)** |
| **ווידג'טים של MCP Apps (`ui://`)** | לקוחות תומכים מציגים כרטיסי משימות (`ui://homecloud/tasks-board.html`) וטבלאות קטלוג (`ui://homecloud/catalog-board.html`) בתוך הצ'אט; כל הלקוחות מקבלים Markdown מובנה |
| **גבולות אבטחה** | פעולות הרסניות או משנות מצב דורשות `confirm=true`; ערכי סודות, גופי אימיילים ותעבורת תורים גולמית לא נחשפים ל-Remote MCP |

## שיטות התחברות

1. **משתמשים ב-Cursor (Cursor Marketplace / OAuth PKCE — מומלץ):** מתקינים את התוסף, לוחצים **Connect** ומתחברים דרך הקונסול (כולל passkeys / MFA), בלי לנהל טוקנים ידנית.
2. **חיבור עם Console JWT (`homecloud login` + `homecloud mcp env`):** ייצוא `HC_ACCESS_TOKEN` מסשן ה-CLI הפעיל עבור Cursor או Claude Code.
3. **סוכנים ואוטומציה (`homecloud mcp token`):** המרת **Access Key קשור למשתמש** (`SigV1` דרך `POST /api/v1/mcp/token`) ל-Bearer JWT קצר־חיים (~שעה). מפתחות service-account נדחים.

## קבוצות הכלים

- **[Tasks — ניהול משימות (19 כלים)](tools.md)** — ממשק מאוחד בסגנון Jira: חיפוש חכם (`@user`, `&label`, `due:overdue`), סכמה, יצירה/עדכון/מעבר סטטוס, תגובות וקבצים מצורפים, תוויות, קישורים, צופים, ארכיון, שיתופים, אזורים (`areas`) ופעולות bulk.
- **[Object Storage ו-Queues — קריאה בלבד (4 כלים)](tools.md)** — רשימת buckets, עיון באובייקטים, רשימת תורים ומצב עומס חי.
- **[שירותי פלטפורמה וחיוב (17 כלים)](tools.md)** — חשבונות, אפליקציות, דומיינים ועדכון רשומות DNS, פונקציות ו-invoke, דיאגרמות, מטא-דאטה של סודות (בלי ערכים), שימוש וחיוב, תיבות דואר ותקצירי נושא בלבד, ומאגרי תמונות IR.
- **[Containers על Compute (5 כלים)](tools.md)** — רשימת שירותי קונטיינרים, משימות ולוגים (מוגבלי אורך), שינוי scale (`confirm=true`) ופריסה מחדש (`confirm=true`).

## השלבים הבאים

- [חיבור Cursor, Claude Code או סוכן אוטומטי](setup.md)
- [מדריך מלא לכל כלי MCP והרשאותיו](tools.md)
