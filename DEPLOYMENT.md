# Cay Agentic Inbox deployment

## Production

- URL: https://inbox.caydock.com
- MCP: https://inbox.caydock.com/mcp
- Worker and private R2 bucket: `agentic-inbox`
- Latest deployment: `39886968-eb05-4fa3-b761-c37a30f329b7`
- Access application: `fc2f1bca-2651-4b67-9f6b-da1cf82b7f55`
- Login: email one-time PIN, allowlisted to `cay.dev@hotmail.com`.
- workers.dev and version preview URLs are disabled.

## Mailboxes and routing

All eight mailboxes have metadata in private R2 under `mailboxes/<address>.json`.
Folders initialize in each mailbox's SQLite Durable Object.

| Address | Existing rule ID | Current action |
| --- | --- | --- |
| contact@w3cay.com | 5de76bd666ad4820b1db7bc3346f3768 | Worker `agentic-inbox` |
| contact@flowcay.com | 6a3138b5d4514497929e0eb87f49b1bc | Worker `agentic-inbox` |
| contact@caydock.com | 20363b85340a4a53bfea55c57019cbbc | Worker `agentic-inbox` |
| contact@worthcay.com | 36cda0cf3d4a480392a9a838edb86c80 | Worker `agentic-inbox` |
| cover@caydock.com | f717a474aefd486fb9bdd9590ebeea45 | Worker `agentic-inbox` |
| dev@caydock.com | 9d3e57fb120d43a3877af450a06c8463 | Worker `agentic-inbox` |
| md@caydock.com | ed341687c2134874bb051f3e1ecdf425 | Worker `agentic-inbox` |
| dino@caydock.com | bf301094fd1048d3849405ab32bd9991 | Worker `agentic-inbox` |

The Worker stores inbound messages and calls `event.forward(FORWARD_TO)` to keep
the existing `cay.dev@hotmail.com` copy. Both operations are awaited. Catch-all
rules and other domains were not changed. Existing Hotmail history was not imported.
Automatic reply settings are disabled.

Each mailbox uses its own brand display name and branded signature. Existing
`support@worthcay.com`, `support@caydock.com` and `cayden@caydock.com` forwarding
rules remain unchanged. No additional catch-all was enabled.

Email Sending is enabled on w3cay.com, flowcay.com, caydock.com and worthcay.com.
The last two use monitor-only DMARC (`p=none`) initially, to avoid disrupting
other existing senders. Sender DNS previews returned no errors. Root receiving
MX records were preserved; sending setup adds records under `cf-bounce`.

The eight product repositories' public contact references were changed locally
to match this table. Those product-site changes have not been deployed by this
mailbox expansion. In particular, do not publish W3Cay's in-progress Astro
migration as an incidental email change.

If inbox delivery fails, restore the existing rule's action (not the MX records):

```sh
cf email-routing rules update <rule-id> --zone <domain> \
  --actions '[{"type":"forward","value":["cay.dev@hotmail.com"]}]'
```

Only run rollback with explicit authorization or to recover a deployment failure
within the user's authorized setup task. Verify routing state before changing it.

## MCP safety

The MCP endpoint was initialized and its tools list verified. It exposes reading,
thread lookup, search, drafts, read-status updates and folder moves. It does not
register `send_email`, `send_reply`, or `delete_email`.

Cloudflare Access protects MCP as well as the UI. It is **not** an unauthenticated
endpoint; external client authentication still needs configuring. Anyone admitted
by the Access policy can access all mailboxes; there is no per-mailbox ACL.
Built-in AI is disabled at the user's request to avoid inference costs:

- `shared/features.ts` sets `AI_ENABLED = false`.
- The Workers AI binding has been removed from deployment.
- Inbound mail no longer invokes the automatic drafting agent.
- Agent HTTP/WebSocket routes return 403; the AI panel is not rendered.
- AI injection scanning and draft verification do not call models. Draft
  verification returns the supplied content unchanged.
- Existing agent DO bindings remain to preserve any historical state, but no AI
  invocation is available. Existing drafts have not been deleted.

Human-reviewed sending remains available in the UI. MCP can still save drafts
provided by an external client without Workers AI usage.

## Rebuild/deploy

Node 24 was used. The upstream Vite plugin produces `build/server/wrangler.json`.
Do not hand-edit that generated file.

```sh
npm ci
npm run typecheck
npm run build
# Production write; requires explicit authorization:
npx wrangler deploy --config build/server/wrangler.json
```

Use the locally installed Wrangler through the project's npm environment.
Account/resource operations should use `cf` instead. Existing CLI credentials were
reused; no deployment API token or Access service token was created.

On this Mac, system proxy discovery showed `http://127.0.0.1:7897`. When necessary,
set HTTP_PROXY, HTTPS_PROXY and ALL_PROXY only for the command; avoid hardcoding
that machine-specific proxy into application code.

## Validation status

- Typecheck and production build passed.
- Authenticated UI and mailbox/folder APIs passed for all eight addresses;
  brand display names and enabled signatures were verified.
- The built-in agent route returned 403 with "Built-in AI is disabled".
- MCP initialization and safe tools list passed.
- Anonymous mailbox and MCP requests were denied.
- All eight exact routing rules were changed and their returned state verified.
- No messages were sent during deployment (except the Access login PIN).
- End-to-end inbound delivery, Hotmail forwarding and human UI sending still need
  a test message using addresses owned by the user. Do not claim delivered until tested.
