# ir

פקודות Image Registry (IR) לתמונות OCI / Docker פרטיות.

## login

מתחבר ל-Docker מול IR עם פרופיל ה-Access Key המוגדר (בלי הזנת username/password ידנית):

```bash
homecloud configure   # פעם אחת: שמירת מזהה + secret
homecloud ir login
```

שקיל ל-pipe בסגנון AWS:

```bash
homecloud ir get-login-password | docker login --username <AccessKeyId> --password-stdin ir.holab.abrdns.com
```

אפשרויות:

- `--registry HOST` — דריסת מארח ה-registry (ברירת מחדל `ir.{apex}`)
- `--print-only` — הדפסת פקודת ה-pipe בלבד; לא מריץ `docker`

Access Key צריך `ir:Push` ו/או `ir:Pull`.

## get-login-password

מדפיס את ה-secret ל-stdout עבור `--password-stdin` (CI / סקריפטים):

```bash
homecloud ir get-login-password | docker login --username "$HOMECLOUD_ACCESS_KEY_ID" --password-stdin ir.holab.abrdns.com
```

## repo, tags ו-lifecycle

עובד עם **Access Key SigV1** או JWT קונסול:

```bash
homecloud ir repo list
homecloud ir repo create myapp
homecloud ir repo get myapp
homecloud ir repo delete myapp --yes

homecloud ir tags list myapp
homecloud ir lifecycle get myapp
homecloud ir lifecycle put myapp --keep-last 10 --protect-tag prod --protect-tag stable
homecloud ir lifecycle put myapp --clear-protected
```

## usage

```bash
homecloud ir usage
homecloud ir usage --output json
```

## דוגמת Push

```bash
docker build -t myapp:1.0 .
docker tag myapp:1.0 ir.holab.abrdns.com/<account_number>/myapp:1.0
docker push ir.holab.abrdns.com/<account_number>/myapp:1.0
```

השתמשו ב-**מספר חשבון** בן 12 ספרות (מסך Registry בקונסול — **פקודות push**). Host מדויק לפי ה-apex (`ir.{apex}`).

## קשור

- [מדריך Image Registry](../../guides/registry.md)  
- [Access Keys](../../getting-started/access-keys.md)  
