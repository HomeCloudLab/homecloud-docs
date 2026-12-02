# הגדרה והתחברות

חברו את ה־IDE או הסוכן שלכם לשרת ה-Remote MCP של HomeCloud בכתובת **`https://mcp.holab.abrdns.com/mcp/`** (`https://mcp.{apex}/mcp/`).

## אפשרות 1: תוסף Cursor / OAuth PKCE (מומלץ)

תוסף Cursor משתמש ב-OAuth 2.0 Authorization Code + PKCE (`CLIENT_ID=homecloud-mcp-public`, מטא־דאטה ב־`https://mcp.{apex}/.well-known/oauth-protected-resource`). אין צורך לנהל או לרענן טוקנים ידנית.

1. התקינו את התוסף **HomeCloud** מ-Cursor Marketplace, או פתחו את קישור ההתקנה המהירה ב-Cursor:

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=homecloud&config=eyJ1cmwiOiJodHRwczovL21jcC5ob2xhYi5hYnJkbnMuY29tL21jcC8iLCJhdXRoIjp7IkNMSUVOVF9JRCI6ImhvbWVjbG91ZC1tY3AtcHVibGljIn19
```

2. כש-Cursor מבקש, לחצו **Connect** והתחברו דרך קונסול HomeCloud (תומך סיסמה, TOTP ו-passkeys).
3. כל כלי ה-MCP המורשים וכרטיסי ה-MCP Apps יופיעו מיד.

מקור התוסף: [HomeCloudLab/homecloud-cursor-plugin](https://github.com/HomeCloudLab/homecloud-cursor-plugin).

## אפשרות 2: Console JWT דרך CLI (`homecloud mcp env`)

מתאים ל-Claude Code או להגדרה ידנית ב־`~/.cursor/mcp.json`.

1. התחברו לסשן קונסול:

```bash
homecloud login            # או: homecloud login --browser
```

2. ייצאו את `HC_ACCESS_TOKEN` (**לעולם אל תשמרו אותו ב־Git**):

=== "bash / zsh"

    ```bash
    # מעטפת נוכחית בלבד
    eval "$(homecloud mcp env)"

    # או שמירה ב-~/.config/homecloud/mcp.env
    homecloud mcp env --persist
    ```

=== "PowerShell"

    ```powershell
    # תהליך נוכחי + שמירה ב-User env של Windows עבור Cursor
    Invoke-Expression (homecloud mcp env --shell powershell --persist)
    ```

להדפסת הטוקן הגולמי בלבד: `homecloud mcp print-token`.

3. הגדירו את הלקוח:

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "homecloud": {
      "url": "https://mcp.holab.abrdns.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${env:HC_ACCESS_TOKEN}"
      }
    }
  }
}
```

**Claude Code:**

```bash
claude mcp add --transport http --scope user homecloud https://mcp.holab.abrdns.com/mcp/ \
  --header "Authorization: Bearer $HC_ACCESS_TOKEN"
```

!!! tip "יש להפעיל מחדש את ה-IDE אחרי --persist"
    Cursor קורא משתני סביבה רק בעליית התוכנה. אחרי `--persist`, סגרו והפעילו **מחדש לגמרי** את Cursor כדי ש־`${env:HC_ACCESS_TOKEN}` יתעדכן.

## אפשרות 3: סוכנים ואוטומציה (`homecloud mcp token`)

סוכנים אוטונומיים ו-CI שלא יכולים להריץ `homecloud login` אינטראקטיבי יכולים להמיר **Access Key קשור למשתמש** (`SigV1`) ל-Bearer JWT קצר־חיים (~שעה) דרך `POST /api/v1/mcp/token`:

```bash
# דורש `homecloud configure` עם Access Key של משתמש
homecloud mcp token --shell bash
# או PowerShell / טוקן גולמי:
homecloud mcp token --shell powershell
homecloud mcp token
```

!!! warning "מפתחות משתמש בלבד"
    מפתחות service-account או role **נדחים** ב־`/api/v1/mcp/token`. כל קריאת MCP נרשמת בביקורת על שם משתמש ספציפי ונאכפת לפי הרשאות ה-IAM שלו.

## אבטחה ומחזור חיי טוקן

- **ביטול טוקנים:** MCP מאמת את ה-JWT מול אותו מנגנון של הקונסול (`session_version`, פעילות משתמש, ביטול מכשיר). ביטול מכשיר ב-`homecloud me devices revoke …` מבטל מיידית גם גישת MCP.
- **הקשר חשבון:** הכלים פועלים על החשבון הפעיל שבסשן/טוקן. החליפו חשבון ב-`homecloud accounts switch` או התחברו מחדש ב-OAuth כדי להחליף חשבון.
- **הגנת Host / Origin:** השרת אוכף הגנת DNS-rebinding ל-`mcp.{apex}` ו-`console.{apex}` — התחברו תמיד ל-`https://mcp.{apex}/mcp/`.
