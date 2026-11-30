# n8n-nodes-tubealfred

Community node for using the TubeAlfred YouTube API and billing usage lookup inside n8n workflows and AI Agent tools.

## Credits

Free accounts start with 50 credits. The free allowance resets to 50 each month on your signup anniversary; unused free credits do not roll over. Resets affect only the free allowance. No credit card required. See the [current pricing and credits](https://tubealfred.com/pricing.md) for plan and usage details.

## Requirements

- n8n with community nodes enabled.
- A TubeAlfred account.
- A TubeAlfred API key with `youtube.read` for YouTube operations and `billing.read` for billing usage.

Create an API key in TubeAlfred:

```text
https://tubealfred.com/app/api-keys
```

Choose **Create key**, select the scopes you need, then copy the key immediately. TubeAlfred only shows the full key once.

## Install

In n8n:

1. Open **Settings**.
2. Open **Community Nodes**.
3. Choose **Install**.
4. Enter:

```text
n8n-nodes-tubealfred
```

Self-hosted installs can also install from npm:

```bash
npm install n8n-nodes-tubealfred
```

## Credentials

Create a **TubeAlfred API** credential in n8n and paste the API key from `https://tubealfred.com/app/api-keys`.

The credential stores the key as a password field and sends it as:

```http
Authorization: Bearer YOUR_TUBEALFRED_API_KEY
```

## Operations

The TubeAlfred node supports:

- Billing: get credit balance and billing usage.
- Video: get details, get transcript.
- Comment: get first page, get paginated page.
- Reply: get first page, get paginated page.
- Channel: get details, about, videos, Shorts, playlists, community posts.
- Search: search query, hashtag search, autocomplete suggestions.
- Playlist: get playlist contents.
- URL: resolve YouTube URLs to canonical identifiers.

The node is marked `usableAsTool`, so n8n AI Agent workflows can call it as a tool after credentials are configured.

For a compact response in scheduled credit checks, use the [REST billing summary](https://tubealfred.com/docs/guides/api-concepts#check-credit-balance-and-usage) from an HTTP Request node.

## Example

Fetch a transcript for a YouTube video:

1. Add a **Manual Trigger** node.
2. Add **TubeAlfred**.
3. Select **Resource**: `Video`.
4. Select **Operation**: `Get Transcript`.
5. Enter a YouTube **Video ID**.
6. Execute the workflow.

## Development

```bash
npm install
npm run lint
npm run build
npm test
```

Operation selectors, schemas, routes, and request mapping are generated from the versioned TubeAlfred contract. Use `npm run contract:sync` to refresh it; builds run `npm run contract:check` to reject drift.

For local n8n testing:

```bash
npm run dev
```

## Publishing

n8n community nodes are npm packages. This package includes a GitHub Actions publish workflow that uses npm provenance, which n8n requires for verified node submissions after May 1, 2026.

Configure npm Trusted Publishing for `tubealfred/n8n-nodes-tubealfred`, then create a GitHub release. The release workflow runs lint, build, tests, and publishes `n8n-nodes-tubealfred` to npm with provenance.
