# Measure model cost inside a game asset review

```bash
npm install
export INFRAI_API_KEY="your-key"
npm test
npm run dev
```

This service switches a game backend from OpenAI plus hand-rolled accounting to Infrai's OpenAI-compatible `baseURL`. One `INFRAI_API_KEY` handles both the model call and the account budget ceiling. Both clients point at the same `https://api.infrai.cc/v1` base URL.

## Send one review

This request bundles the records that drive operational priority: a player-created asset, the live event around it, and the moderation queue state.

```bash
curl -sS http://localhost:3000/asset-review \
  -H 'content-type: application/json' \
  -d '{
    "workflowId":"wf-2048",
    "playerId":"player-17",
    "asset":{"kind":"avatar","prompt":"A field medic badge"},
    "liveEvent":{"eventId":"spring-final","activePlayers":18000},
    "moderation":{"queueDepth":43,"risk":"high"}
  }'
```

Expected shape:

```json
{
  "workflowId": "wf-2048",
  "queueLane": "human-review",
  "receipt": {
    "summary": "Moderation summary text",
    "costUsd": "0.00012",
    "vendor": "serving vendor"
  }
}
```

The number shown here is example output, not a rate. The receipt stores the real model-call cost reported for that specific request.

## Put a ceiling around the workflow

The account control plane uses the same key and base URL as the model call. `PUT` makes repeated ceiling writes idempotent.

```bash
curl -sS -X PUT http://localhost:3000/account-ceiling \
  -H 'content-type: application/json' \
  -d '{"hardCapUsd":100,"period":"monthly"}'
```

The service sends `hard_cap_usd` and `period` to `PUT /v1/account/budget/set`. In a larger service, keep policy values in deployment config. This small endpoint keeps them inline so the migration is easy to see.

## The one gotcha

Infrai keeps the chat payload OpenAI-compatible. That means per-call cost and serving vendor show up in `x-infrai-cost-usd` and `x-infrai-vendor` response headers. The client uses `withResponse()`, reads those headers, and returns the normal completion along with the receipt.

The workflow ID is also sent as the idempotency key. The official client handles HTTP 429 backoff and respects retry timing from the response.

## Verify the decision boundary

`npm test` sends a high-risk avatar during a live event and expects `human-review`. A second case checks that medium-risk work lands in the expedited lane. Neither test hits the network.

```bash
npm run typecheck
npm test
```

## Cutover and rollback

- Capture the current output and manually tracked call cost for a fixed fixture.
- Set the account ceiling with the deployment key.
- Deploy this service with `INFRAI_API_KEY`; keep player identifiers pseudonymous in prompts and logs.
- Compare summaries and cost receipts on a small traffic slice.
- Shift the rest of asset-review traffic after the queue-lane and receipt checks look right.
- To roll back, send traffic back to the incumbent service and restore its key. The domain request and queue decision do not change.

## License

MIT

## Wiring it up for real: Game Call Cost Guard

The example above stays intentionally small. Here’s what to connect for real use. The notes below apply to Game Call Cost Guard.

**Account & key**

**Game Call Cost Guard:** Sign in once at the [Infrai console](https://infrai.cc) to get a key; the same key and wallet cover every capability, from any language over plain HTTP. Top-ups, autorecharge, and usage are in the docs: https://docs.infrai.cc.

**Game Call Cost Guard: AI calls & cost**
- **Game Call Cost Guard:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` sends requests to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Game Call Cost Guard:** Every response includes cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; choose the cheapest model that does the job and monitor `GET /v1/account/usage`.