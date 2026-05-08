# Credit Union Overdraft Prevention Agent — Demo

A self-contained, single-file HTML demo showing an agent that proactively detects an upcoming overdraft, notifies the member by SMS, presents resolution options, and executes the chosen action — preventing NSF fees and merchant blackballing before the checks ever clear.

Built for Vectara as a differentiated example of **task automation** (not just chat) for credit-union prospects.

## Run locally

It's pure static HTML/CSS/JS — no build step. Open `index.html` in a browser, or:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Deploy on Render

This repo is configured for Render's **Static Site** service. The included `render.yaml` will be picked up automatically.

1. Push this repo to GitHub.
2. On Render, click **New → Static Site** and connect the repo.
3. Render reads `render.yaml`; no other configuration needed.

Manual settings (if you skip the YAML):

- **Build command:** _(leave blank)_
- **Publish directory:** `.`

## Demo flow

The center pane is a phone mockup showing an SMS thread between the credit union and the member. The left pane shows the agent's activity timeline; the right pane shows the member's account state and the projected vs. actual financial impact.

Press **Run Scenario** to walk through:

1. Nightly account-risk scan detects 5 checks scheduled to clear that will overdraw the member by $802.18
2. Agent sends a proactive SMS with the itemized checks and four resolution options
3. Tap any option (transfer from savings, charge to credit card, deposit cash by 3 PM, or accept the bounce) to see the agent execute and confirm
4. Right pane updates balances and impact; activity log shows full audit trail

Speed selector (1× / 2× / 4×) lets you fit the playback to a fixed speaking slot. Reset to run again.
