# Connector Dependencies

External services this plugin needs. None of them ship with credentials — configure each before real use.

## lqhd-mcp-server (MCP, HTTP)

- **Declared in**: `.mcp.json` (`type: http`), loaded automatically when the plugin is enabled in Qoder.
- **Placeholder**: `http://localhost/mcp`. Start your LQHD workbench server and replace this URL with the real endpoint. Either edit the plugin's `.mcp.json`, or override it with a same-named server in user-level settings (`~/.qoder-cn/settings.json` for Qoder CN, `~/.qoder/settings.json` for Qoder), then run `/mcp reload` (or `qodercn mcp reload`).
- **Resources accessed**: company / contact / email records, workbench app-data (country config, boundaries, region names, ports, `email-templates`), report registrations and read-only audit queries.
- **Used by**: Step 5 of Workflow A (inject leads, scores, emails, profile summary); Teyi company list (insert company data); Teyi contact list (pull company + public emails + stored contacts, insert new contacts); `lqhd-workbench-sync` (idempotent ingestion, enrichment, new-country setup, audits); `lqhd-followup-agent` (email history, send/bounce registration, devStatus); `lqhd-mail-template` (upsert/get app-data).
- **Permission boundary**: needs read + write access to the workbench data listed above. No API keys, OAuth secrets or account passwords are bundled in this plugin.
- **Failure policy**: if the server is not connected, tools are missing, or no records are found, report it truthfully and present the complete results for manual handling. Never fabricate a successful injection or pull.

## Mail sending, templates and profile (MCP-only)

- **Single entry point**: the workbench MCP `lqhd-mcp-server`. The plugin never reads, writes or auto-creates `config/`, `config/mail.json`, `profile/profile.md` or any local mail/profile file — including in new projects.
- **User profile**: AppData key `user-profile` (read via `get-app-data`, written via `upsert-app-data`). This is the Profile Gate's only source of truth.
- **Email templates**: AppData key `email-templates` (read via `get-app-data`, written via `upsert-app-data`, mode `merge` by template id).
- **SMTP/IMAP settings**: AppData key `smtp-settings`, configured in the workbench settings page; the plugin does not display or print the authorization code.
- **Sending**: MCP `send-email` (use `dryRun: true` for the pre-send check). EmailRecord is written by the workbench; NEW → CONTACTED advances automatically.
- **Follow-up**: `get-mail-conversations` / `query-emails` / `mark-email` via MCP. Bounce causes and remedies are documented in `skills/lqhd-mail-delivery/references/bounce-codes.md`.
- **Safety**: all sends are gated on explicit user confirmation; never hardcode mailbox credentials. Failures are reported truthfully — never claim a local-only save or a successful send when MCP is unavailable.

## Spreadsheet input (Teyi xlsx)

- Teyi Consulting exports use 36 columns. Read them with Python (`openpyxl` / `pandas`) via Bash or with the Qoder Excel plugin. Columns **A–R** hold company information, **S–AJ** hold contact information.
- Determine the sheet type (company list vs contact list) before routing; see `qoder.md` and the two Teyi subagent definitions.

## Uninstall note

Uninstalling the plugin removes its local package and registration. Any OAuth grants or mailbox permissions you configured on external platforms may need to be revoked separately on those platforms.
