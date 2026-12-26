# AttuneMail for Python

Read customers, edit email drafts, synchronize contacts and record events with the AttuneMail API. This package requires Python 3.11 or later and Git.

## Install from GitHub

```sh
python -m pip install "attunemail @ git+https://github.com/AttuneMailHQ/attunemail-python.git"
```

Import `Configuration`, `ApiClient`, `WorkspaceApi` and `UpdateEmailRequest` from `attunemail`. For reproducible installs, append `@` and a full commit SHA to the Git URL.

## Read and edit one email

1. Open a campaign draft or a workflow email draft in AttuneMail. Choose **Edit with your AI** and copy the link. Use its final `em_` ID.
2. Keep the matching **Edit email content** key on your server. Pass it as `access_token` to `Configuration`. Use that configuration with an `ApiClient` context manager and pass the client to `WorkspaceApi`.
3. Call `get_email` with the ID. Read `data.actual_instance` to get the draft. A delivery ID with a workspace read key returns a status record instead.
4. Pass the ID and an `UpdateEmailRequest` to `update_email`. Include the latest `save_token`, a unique `request_id` and the fields you are changing. Omit `html` for a subject edit. A body edit replaces the complete HTML.
5. Read the email again. Retry an identical request with the same request ID. After a conflict, fetch the latest draft before editing.

Saving a draft leaves delivery and workflow publication under your control.

## Explore the client

| Task | Generated API |
| --- | --- |
| Read customers, work with drafts and manage tasks | [WorkspaceApi](attunemail/api/workspace_api.py) |
| Record customer events | [CustomerEventsApi](attunemail/api/customer_events_api.py) |
| Synchronize contacts | [ContactSyncApi](attunemail/api/contact_sync_api.py) |
| Use the Model Context Protocol | [MCPApi](attunemail/api/mcp_api.py) |

Use only one credential per configuration. Workspace permissions, event keys and contact source secrets are separate. For signed requests, sign the exact bytes of the transmitted body. Check [authentication and endpoint requirements](https://www.attunemail.com/docs/api-reference).

Generated from the [public OpenAPI specification](https://www.attunemail.com/openapi.json) using OpenAPI Generator’s `python` target. [SDK index and generator settings](https://github.com/AttuneMailHQ/attunemail-sdks).
