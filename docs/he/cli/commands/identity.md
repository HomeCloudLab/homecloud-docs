# me, access-keys, iam, users

ניהול זהויות והרשאות מהטרמינל. דורש CLI **0.3.0+** / SDK **0.6.0+**.

לכל הפקודות יש `--profile` ו-`--output table|json|yaml|jsonl`. ה-CLI **לא** מבצע בדיקות הרשאה בעצמו: כש-API מחזיר 403 מוצגת ההרשאה החסרה
(`Permission denied: your identity is missing permission 'iam.manage'.`) והפקודה נכשלת. פקודות הרסניות מבקשות אישור, אלא אם הועבר `--yes`.

## מטריצת אימות

| פקודה | Access Key | הערות |
|-------|------------|-------|
| `me whoami`, `me context`, `me permissions` | מפתח המשויך למשתמש או JWT | מפתחות service-account / role נדחים |
| `me` (show) | JWT; עם Access Key בלבד — חוזר ל-`whoami` | ה-API לא מקבל SigV1 ב-`/auth/me` |
| `me update`, `me mfa`, `me devices …` | **JWT בלבד** (`homecloud login`) | ה-API לא מקבל SigV1 ב-`/auth/*` |
| `access-keys …`, `iam …`, `users …` | מפתח המשויך למשתמש או JWT | דורש את הרשאת ה-IAM המתאימה |

## פקודות

```bash
homecloud me whoami
homecloud me permissions [--user <id>]
homecloud me devices revoke --others --yes
homecloud me update --display-name "Ada" --theme midnight

homecloud access-keys list|create|delete|rotate      # הסוד מוצג פעם אחת בלבד

homecloud iam policies list|get|create|new-version|delete
homecloud iam roles list|get|create|delete|attach|detach|trust
homecloud iam groups list|get|create|delete|add-member|remove-member
homecloud iam service-accounts list|get
homecloud iam attachments list|attach|detach --type user --id <id>
homecloud iam simulate so:GetObject --resource '*'

homecloud users list|create|update|delete
homecloud users members list|invite|update|remove
```

מדיניות, תפקידים וקבוצות מקבלים UUID **או** שם. קריאה דורשת `iam.read`, כתיבה `iam.manage`; חברים: `members.manage` / `members.invite`.

## operations, audit ו-quotas

```bash
homecloud operations get <operation-id>             # מצב ושגיאות של פעולה אסינכרונית (resources.read)
homecloud audit list [--limit 50] [--action …]      # יומן ביקורת חשבוני (audit.read)
homecloud audit list --resource-type bucket --user-id <uuid>
homecloud quotas list                               # מגבלות מכסה וניצולת נוכחית
```

ראו גם: [אימות](../authentication.md), [IAM](../../guides/iam.md).
