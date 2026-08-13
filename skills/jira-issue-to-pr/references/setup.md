# Jira → PR setup reference

## Jira access — two options

**Option 1 (preferred): Atlassian remote MCP**

```bash
cline mcp install jira --transport http https://mcp.atlassian.com/v1/mcp/authv2
```

Complete the OAuth flow on first use. Works for Jira Cloud; handles auth for you.

**Option 2: API token + REST**

1. Create a token: https://id.atlassian.com/manage-profile/security/api-tokens
2. Export on the hub host (e.g. in the hub user's shell profile):
   ```bash
   export JIRA_BASE_URL="https://acme.atlassian.net"   # no trailing slash
   export JIRA_EMAIL="alice@acme.com"
   export JIRA_API_TOKEN="<token>"
   ```
3. Verify:
   ```bash
   curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" "$JIRA_BASE_URL/rest/api/3/myself" | head -c 200
   ```

## GitHub access

`gh auth login` on the hub host (token needs `repo` + `workflow`), or
`gh auth token` from a secrets manager injected into the hub environment. Verify with
`gh auth status` and a test: `gh repo view <owner>/<repo>`.

## JQL used by the automation

```
project = ENG AND labels = create-pr AND statusCategory != Done ORDER BY updated DESC
```

- Search endpoint: `POST /rest/api/3/search/jql` (the current, non-deprecated one).
- Label application time precision: `GET /rest/api/3/issue/{key}/changelog` — only if
  the project reuses labels (see Known Limitation in SKILL.md).

## Cron reference

`*/15 * * * *` every 15 min · `*/5 * * * *` every 5 min (floor — each match = an agent run) ·
`0 * * * *` hourly. Cron runs in the hub host's timezone.

## Troubleshooting

| Symptom | Fix |
|---|---|
| 401 from Jira | Email/token mismatch; regenerate the API token |
| JQL returns nothing | Label doesn't exist in the project, or wrong project key |
| PR creation fails | `gh` token lacks `repo`/`workflow`, or repo name in ticket body is wrong |
| Old tickets suddenly dispatched | First-run baseline was reset; only delete the state file intentionally |
