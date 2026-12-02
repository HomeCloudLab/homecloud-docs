# diagrams

Manage account architecture diagrams from the CLI.

**Auth:** console JWT (`homecloud login`) or a **user-bound** Access Key (SigV1). Requires `diagrams.read` / `diagrams.create` / `diagrams.update` / `diagrams.delete`. Pass `--revision` on patch when updating `document` to avoid conflicts.

```bash
homecloud diagrams list
homecloud diagrams get DIAGRAM_ID
homecloud diagrams create "Production plan" --description "Draft"
homecloud diagrams create "Import" --document-file ./diagram.json
homecloud diagrams patch DIAGRAM_ID --name "Production architecture"
homecloud diagrams patch DIAGRAM_ID --document-file ./diagram.json --revision 3
homecloud diagrams delete DIAGRAM_ID --yes

# Public share links
homecloud diagrams shares list DIAGRAM_ID
homecloud diagrams shares create DIAGRAM_ID --expires-in 7d --label "Client review"
homecloud diagrams shares revoke DIAGRAM_ID SHARE_ID --yes
```

| Command | Permission |
|---------|------------|
| `list` / `get` / `shares list` | `diagrams.read` |
| `create` | `diagrams.create` |
| `patch` / `shares create\|revoke` | `diagrams.update` |
| `delete` | `diagrams.delete` |

Guide: [Diagrams](../../guides/diagrams.md).
