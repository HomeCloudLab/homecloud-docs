# קטלוג כלי MCP

כל הכלים שלהלן זמינים בשרת ה-Remote MCP (`https://mcp.{apex}/mcp/`). כל קריאה נבדקת בזמן אמת מול Identity (`/internal/identity/v1/access`) בהתאם למדיניות ה-IAM של המשתמש.

**מוסכמות:**

- כלים המסומנים ב-**`confirm=true`** חסומים לביצוע ללא העברת `confirm: true` מפורשת.
- העדיפו תמיד כלי רשימה קומפקטיים (`*_list`, `tasks_search`), וקראו לכלי `*_get` רק עם המזהה המבוקש.
- לקוחות התומכים ב-**MCP Apps** (`io.modelcontextprotocol/ui`) מציגים ווידג'טים אינטראקטיביים (`ui://homecloud/tasks-board.html` למשימות, `ui://homecloud/catalog-board.html` לקטלוג). כל לקוח מקבל גם פלט Markdown נקי.

---

## Tasks — ניהול משימות (19 כלים)

ממשק משימות מאוחד בסגנון Jira. מזהי משימות (`key`) מקבלים מספר (`"12"`) או מפתח מלא (`"TASK-12"`).

### עקרונות עבודה וחיפוש

- **הריצו קודם `tasks_schema`** לפני `tasks_create` או `tasks_transition` כדי להשתמש בסטטוסים, מעברים וסוגים תקפים מהחשבון.
- **תחביר חיפוש (`q`):** תומך ב-`@username` (`@me`), `&label`, `type:task|bug|…`, `status:open|…`, `due:overdue|today|week`, `area:<uuid>|none`, `priority:p1..p5`, וכן אזכורי שירותים `#service/path`.
- **עדיפויות (`priority`):** מקבל `p1..p5`, `1..5`, אנגלית (`critical`, `urgent`, `high`, `medium`, `normal`, `low`, `lowest`) או עברית (`קריטי`, `גבוה`, `בינוני`, `נמוך`, `נמוך מאוד`).
- **אזורים (`area_id`):** שם המוצר של אזורי משימות (מקביל ל-`project_id`).

### סכמה, משתמשים וקריאה

| כלי | מה עושה ומתי להשתמש | פרמטרים עיקריים | הרשאה |
|-----|---------------------|-----------------|--------|
| `tasks_schema` | מחזיר סוגים, סטטוסים, מעברי סטטוס מותרים, עדיפויות ופורמטי תיאור חיים. **לקרוא לפני יצירה או שינוי סטטוס.** | — | `tasks.read` |
| `tasks_search` | **כלי החיפוש הראשי.** מסנן לפי `q` או פילטרים מובנים; מחזיר כרטיסי משימות ו-cursor לעימוד. | `q`, `type`, `status`, `assignee`, `label`, `area_id`, `priority`, `due`, `archived`, `external_id`, `limit`, `cursor`, `sort`, `compact`, `fields` | `tasks.read` |
| `tasks_get` | שליפת פירוט מלא למשימה אחת (תיאור מלא, יוצר, שם אזור, תאריך יעד, תוויות). | `key` (חובה), `mark_seen` (`false` כברירת מחדל), `compact`, `fields` | `tasks.read` |
| `tasks_activity` | ציר הזמן ההיסטורי המלא כולל תוכן תגובות, ציטוטים, ריאקציות ומצביעי `so_uri` לקבצים מצורפים. | `key` (חובה), `limit` (ברירת מחדל 50, מקסימום 500) | `tasks.read` |
| `tasks_people_list` | רשימת משתמשי החשבון לצורך הקצאות וחיפוש `@username`. | — | `tasks.read` |
| `tasks_labels_list` | קטלוג התוויות ברמת החשבון. | `include_archived` (`false` כברירת מחדל) | `tasks.read` |

### יצירה, עריכה, סטטוס ופעולות Bulk

| כלי | מה עושה ומתי להשתמש | פרמטרים עיקריים | הרשאה |
|-----|---------------------|-----------------|--------|
| `tasks_create` | יצירת משימה, באג או תת־משימה (`parent_key`). | `title` (חובה), `type`, `description`, `description_format`, `status`, `assignees`, `due_at`, `area_id`, `priority`, `label_names`, `parent_key`, `external_id`, `compact`, `fields` | `tasks.create` |
| `tasks_update` | עדכון שדות במשימה קיימת (כותרת, תיאור, מוקצים, תאריך יעד, תוויות, עדיפות, אזור, משימת אב). | `key` (חובה), `title`, `description`, `description_format`, `type`, `status`, `priority`, `assignees`, `due_at`, `area_id`, `parent_key`, `label_names`, `clear_assignee` | `tasks.update` |
| `tasks_transition` | שינוי סטטוס בלבד לפי מעברי ה-workflow המוגדרים ב-`tasks_schema`. | `key` (חובה), `status` (חובה) | `tasks.update` |
| `tasks_bulk` | יצירה/עדכון מרוכז של עד 100 משימות (`action="upsert"`), עדכון לפי `external_id`, או מחיקה מרוכזת (`action="delete"` עם **`confirm=true`**). | `action` (`upsert` \| `delete`), `items[]`, `keys[]`, `external_id`, `confirm` | `tasks.create` + `tasks.update` (`upsert`) · `tasks.delete` (`delete`) |

### תגובות, תוויות, קישורים, מחזור חיים ושיתוף

| כלי | מה עושה ומתי להשתמש | פרמטרים ופעולות | הרשאה |
|-----|---------------------|-----------------|--------|
| `tasks_comment` | קריאה וניהול תגובות וקישורי הורדה לקבצים מצורפים. | `key` (חובה), `action`: `add` (ברירת מחדל, דורש `body`, אופציונלי `quote_comment_id`), `list`, `get` (`comment_id`), `update` (`comment_id` + `body`), `delete` (`comment_id` + **`confirm=true`**), `react` (`comment_id` + `reaction_id`), `file_url` (`comment_id` + `so_uri` → קישור הורדה חתום) | `tasks.read` (`list`/`get`/`file_url`) · `tasks.update` (`add`/`update`/`react`) · `tasks.delete` (`delete`) |
| `tasks_label` | הוספה או הסרה של תווית ממשימה. | `key` (חובה), `action` (`add` \| `remove`), `name`, `color`, `label_id` | `tasks.update` |
| `tasks_link` | קישור משימות זו לזו או למשאבי פלטפורמה (`resource_type` + `resource_id`), רשימת קישורים או הסרה. | `key` (חובה), `action`: `link` (`to_key` + `relation_type` **או** `resource_type` + `resource_id`), `list`, `unlink` (`relation_id` או `link_id` + **`confirm=true`**) | `tasks.read` (`list`) · `tasks.update` (`link`/`unlink`) |
| `tasks_watch` | הפעלה או ביטול מעקב התראות למשימה. | `key` (חובה), `action` (`watch` \| `unwatch`), `user` (`"me"` ברירת מחדל) | `tasks.update` |
| `tasks_archive` | העברה לארכיון (אופציונלית כ-cancelled) או שחזור משימה מארכיון. | `key` (חובה), `action` (`archive` \| `restore`), `cancel` | `tasks.update` |
| `tasks_share` | צפייה, יצירה (הלינק הציבורי מוצג פעם אחת בלבד) או ביטול קישורי שיתוף ציבוריים למשימה. | `key` (חובה), `action`: `list`, `create` (`expires_in`, `label`, `include_discussion`), `revoke` (`share_id` + **`confirm=true`**) | `tasks.update` |
| `tasks_areas` | רשימת אזורי משימות (`areas`) או יצירת אזור חדש. | `action` (`list` \| `create`), `name`, `slug`, `description` | `tasks.read` (`list`) · `tasks.create` (`create`) |
| `tasks_projects` | **כינוי מיושן** ל-`tasks_areas` — העדיפו `tasks_areas`. | זהה ל-`tasks_areas` | `tasks.read` / `tasks.create` |
| `tasks_delete` | מחיקה צמיתות של משימה. העדיפו `tasks_archive` להסרה רכה. | `key` (חובה), **`confirm=true`** | `tasks.delete` |

---

## Object Storage ו-Queues — קריאה בלבד (4 כלים)

צפייה במשאבי אחסון אובייקטים ותורים ממישור הבקרה.

| כלי | מה עושה ומתי להשתמש | פרמטרים עיקריים | הרשאה |
|-----|---------------------|-----------------|--------|
| `so_list_buckets` | רשימת ה-buckets בחשבון (כולל סימון buckets מנוהלים). | — | `resources.read` |
| `so_list_objects` | עיון באובייקטים בתוך bucket לפי prefix או רקורסיבית. | `bucket` (חובה), `prefix`, `recursive` (`false` כברירת מחדל), `page_size` (1–1000, ברירת מחדל 100) | `resources.read` |
| `mq_list_queues` | רשימת הגדרות התורים; `live=true` מוסיף עומק תור חי וספירת DLQ. | `live` (`false` כברירת מחדל) | `resources.read` |
| `mq_get_queue` | קבלת הגדרות ומגבלות של תור בודד. | `queue_name` (חובה) | `resources.read` |

---

## שירותי פלטפורמה וחיוב (17 כלים)

ניהול מלאי החשבון, הרצת פונקציות, דיאגרמות, עדכון DNS, מטא־דאטה מאובטחת לסודות ודואר, ונתוני שימוש וחיוב.

| כלי | מה עושה ומתי להשתמש | פרמטרים ומגבלות | הרשאה |
|-----|---------------------|-----------------|--------|
| `accounts_list` | רשימת חשבונות HomeCloud שהמשתמש חבר בהם. | `limit` | `resources.read` |
| `apps_list` | רשימת אפליקציות פרוסות (סיכום קומפקטי), עם סינון אופציונלי לפי פרויקט או סטטוס. | `project_id`, `status`, `limit` | `resources.read` |
| `apps_get` | פרטי אפליקציה קומפקטיים לפי מזהה. | `application_id` (חובה) | `resources.read` |
| `domains_list` | רשימת דומיינים בחשבון. | `limit` | `resources.read` |
| `domains_get` | קבלת פרטי דומיין ומצב אימות DNS. | `domain_id` (חובה) | `resources.read` |
| `domains_record_upsert` | יצירה (`POST`) או עדכון (`PATCH` עם `record_id`) של רשומת DNS בדומיין מנוהל. **דורש `confirm=true`.** | `domain_id`, `type`, `record`, `host`, `ttl` (60–86400, ברירת מחדל 300), `priority`, `record_id`, `mode`, **`confirm=true`** | `domain.attach` |
| `functions_list` | רשימת פונקציות serverless (`id`, `name`, `runtime`, `status`). | `limit` | `resources.read` |
| `fn_invoke` | הרצת פונקציה דרך Console JWT והחזרת מטא־דאטה קומפקטית (`id`, `status`, `duration_ms`, `has_response`, `error`). | `function_name` (חובה), `event` (אובייקט JSON עד 32 KiB), `version_id`, `async_mode` | `function.invoke` |
| `diagrams_list` | רשימת דיאגרמות ארכיטקטורה (`id`, `name`, `updated_at`). | `limit` | `diagrams.read` |
| `diagrams_get` | סיכום דיאגרמה (ללא גוף ה-JSON המלא של הגרף כדי לא להעמיס על חלון ההקשר). | `diagram_id` (חובה) | `diagrams.read` |
| `diagrams_create` | יצירת דיאגרמת ארכיטקטורה חדשה, אופציונלית עם מסמך JSON ראשוני. | `name` (חובה), `description`, `document` (אובייקט JSON עד 256 KiB) | `diagrams.create` |
| `secrets_list` | רשימת שמות, מזהים ו-ARN של סודות. **מטא־דאטה בלבד — לעולם לא מחזיר ערכי סודות.** | `limit` | `secrets.read` |
| `usage_summary` | סיכום כמויות שימוש נמדדות בחשבון. | — | `billing.read` |
| `billing_summary` | סקירת חיוב חודשית ואומדן עלויות בחשבון. | — | `billing.read` |
| `mail_list_mailboxes` | רשימת תיבות דואר בחשבון (`id`, `address`, `display_name`, `unread_count`). | `limit` | `resources.read` |
| `mail_list_messages` | מטא־דאטה של הודעות דואר (`from`, `to`, `status` ו-`subject_snippet` עד 160 תווים). **לעולם לא מחזיר גופי הודעות (`body_text`/`body_html`).** | `mailbox_id`, `folder`, `direction`, `status`, `search`, `cursor`, `limit` (מקסימום 50) | `resources.read` |
| `ir_list_repos` | רשימת מאגרי Image Registry וכתובת ה-registry. | `limit` | `resources.read` |

---

## Containers על Compute (5 כלים)

צפייה ושליטה בשירותי קונטיינרים מנוהלים ב-HomeCloud Compute.

| כלי | מה עושה ומתי להשתמש | פרמטרים ומגבלות | הרשאה |
|-----|---------------------|-----------------|--------|
| `containers_list` | רשימת שירותי קונטיינרים (`id`, `name`, `status`, `region_code`, `desired_count`, `generation`). | `limit` | `containers.read` |
| `containers_get` | פרטי שירות אחד + עד 20 מזהי tasks אחרונים (לשימוש ב-`containers_logs`). | `service_id` (חובה), `limit` | `containers.read` |
| `containers_logs` | שליפת לוגים של task בצורה מדורגת באמצעות `after_sequence`. | `task_id` (חובה), `after_sequence`, `limit` (ברירת מחדל 50, מקסימום 200 שורות; עד 500 תווים לשורה) | `containers.read` |
| `containers_scale` | שינוי `desired_count` של שירות קונטיינרים ללא יצירת revision חדש. **דורש `confirm=true`.** | `service_id` (חובה), `desired_count` (0–100), **`confirm=true`** | `containers.update` |
| `containers_force_redeploy` | הפעלת rollout חדש על בסיס ה-revision הנוכחי. **דורש `confirm=true`.** | `service_id` (חובה), **`confirm=true`** | `containers.update` |

---

## יכולות שאינן חשופות במכוון ב-Remote MCP

פעולות רגישות או עתירות תעבורה נשארות מחוץ ל-Remote MCP מטעמי אבטחה והפרדת מישורים:

- **ערכי סודות (`secrets get`):** Remote MCP חושף `secrets_list` (מטא־דאטה בלבד) כדי שערכי סודות לא ייכנסו ל-context של מודלי שפה. לשליפת ערכים השתמשו בקונסול או ב-`homecloud secrets get`.
- **גופי אימיילים מלאים:** `mail_list_messages` מחזיר כותרת מקוצרת בלבד לצמצום חשיפת PII והזרקות פרומפט.
- **העברת קבצים ותורים (`mq send`/`receive`, `so cp`/`sync`):** תעבורת data-plane מבוססת Access Key מתבצעת דרך ה-[CLI](../cli/index.md) וה-[SDK](../sdk/index.md).
- **הרצת Function URL עם HMAC:** מתוך MCP משתמשים ב-`fn_invoke` (JWT), וב-Access Key מריצים דרך `homecloud fn invoke` או ה-SDK.
