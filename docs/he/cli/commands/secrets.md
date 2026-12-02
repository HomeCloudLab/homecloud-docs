# secrets

פקודות **list** / **describe** / **create** / **delete** של Secrets פועלות עם Access Key SigV1 במישור הניהול (ללא צורך ב-`homecloud login`, וגם JWT מתקבל). פקודות **get** / **put** / **set** פועלות במישור הנתונים (Access Key). המודל הקנוני הוא מפה שטוחה `string → string`. JSON/YAML מקוננים ומפתחות כפולים נדחים.

- `list` / `describe` מחזירים מטא־דאטה (`version`, `key_names`, `approx_size_bytes`) ללא ערכים (`secrets.read`).
- `create` יוצר סוד חדש; ניתן לאתחל ערכים ב-`KEY=VALUE` או `--file`.
- `put` **מחליף** את כל הסוד כברירת מחדל (מפתחות שלא נשלחו נמחקים).
- `put --merge` / `set` **מעדכנים/יוצרים** רק את המפתחות שנשלחו; השאר נשאר.
- `get --key` מחזיר תת־קבוצה (מפתח חסר → שגיאה).
- `delete` מוחק צמיתות את הסוד וכל גרסאותיו (`secrets.delete`, `--yes`).

`--format` בוחר את קודק הערכים (`json` | `env` | `yaml`). זה נפרד מ-`--output` הגלובלי למעטפות תגובה.

## list, describe ו-create

```bash
homecloud secrets list
homecloud secrets describe my-secret

homecloud secrets create my-secret --description "app credentials"
homecloud secrets create my-secret API_KEY=test DB_HOST=db.internal
homecloud secrets create my-secret --format env --file .env
```

## get

```bash
homecloud secrets get my-secret
homecloud secrets get my-secret --format env
homecloud secrets get my-secret --key API_KEY --key DB_HOST
homecloud secrets get my-secret -k API_KEY --format env
```

Stdout הוא המפה המסודרת (לא מעטפת metadata).

## put

```bash
# החלפת כל המפה
homecloud secrets put my-secret --format env --file .env

# upsert מפתחות בלבד
homecloud secrets put my-secret --merge --format json --file patch.json
```

## set

הוספה/עריכה של זוגות `KEY=VALUE` (תמיד merge):

```bash
homecloud secrets set my-secret API_KEY=rotated DB_HOST=db.internal
```

## delete

```bash
homecloud secrets delete my-secret --yes
```

## קשור

- [מדריך Secrets](../../guides/secrets.md)  
- [Authentication](../authentication.md)  
