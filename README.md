[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

# 🏙️ agent-floors — a tower of AI-run companies

Every floor is a business. Each business has **its own agent** — a persona (company + roles) with its own system prompt, not a shared chat call. Enter an office and run its daily shift: the agent reports what it did, one result, and one decision that needs a human.

Built for quest [#17999](https://github.com/pollinations/pollinations/issues/17999).

## The agent layer
| Step | Call |
|---|---|
| Run the daily shift | `POST https://gen.pollinations.ai/v1/chat/completions` with a per-floor `system` prompt (company + roles), base model `deepseek/deepseek-v4-flash` |
| Pay | the visitor's scoped BYOP key (5 Pollen, 7 days, text only) |
| Browse the building | static list + the agent's own stored reports |

Each floor's persona lives in `floorAgent()` in `index.html`; the optional managed-agent helpers remain in [`pollinations-client.js`](./pollinations-client.js).

## Paying with your own Pollen
```html
<polli-connect app-key="pk_…" budget="5" expiry="7" models="text" hide-buy-pollen></polli-connect>
```

Visitors approve a scoped key on the Pollinations consent screen — 5 Pollen, 7 days, text only. Every agent call bills **their own** balance, and they can revoke the key whenever they want. No pasted secrets.

## What is in the building
- **8 floors** with companies (copy studio, research lab, software foundry, outreach, creative, bookkeeping, support, reports)
- **1 open floor** anyone can claim — name it, describe it, name the agent roles, and it becomes yours
- **Directory** of every company in the tower
- **Rotatable 3D tower** — drag to spin, click a floor to walk in
- Shift reports persist locally so the building remembers what each agent did

## Run
Open the live app, or `python3 -m http.server` in the folder. Fully client-side.
