# diagrams

ניהול דיאגרמות ארכיטקטורה בחשבון מ־CLI.

**אימות:** JWT קונסול (`homecloud login`) או Access Key **קשור למשתמש** (SigV1). נדרשות `diagrams.read` / `diagrams.create` / `diagrams.update` / `diagrams.delete`. ב־patch של `document` העבירו `--revision` כדי למנוע התנגשויות.

```bash
homecloud diagrams list
homecloud diagrams get DIAGRAM_ID
homecloud diagrams create "Production plan" --description "Draft"
homecloud diagrams create "Import" --document-file ./diagram.json
homecloud diagrams patch DIAGRAM_ID --name "Production architecture"
homecloud diagrams patch DIAGRAM_ID --document-file ./diagram.json --revision 3
homecloud diagrams delete DIAGRAM_ID --yes

# קישורי שיתוף ציבוריים
homecloud diagrams shares list DIAGRAM_ID
homecloud diagrams shares create DIAGRAM_ID --expires-in 7d --label "Client review"
homecloud diagrams shares revoke DIAGRAM_ID SHARE_ID --yes
```

| פקודה | הרשאה |
|-------|--------|
| `list` / `get` / `shares list` | `diagrams.read` |
| `create` | `diagrams.create` |
| `patch` / `shares create\|revoke` | `diagrams.update` |
| `delete` | `diagrams.delete` |

מדריך: [דיאגרמות](../../guides/diagrams.md).
