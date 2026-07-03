# AI Estimate Assistant — by EVRT

A live, interactive product demo: an AI-style estimate & booking assistant for
home-service businesses (roofing, siding, gutters, windows). It greets a visitor,
qualifies them, gives an instant ballpark quote, and books a free inspection —
capturing name, phone, address, and preferred time.

**Two jobs at once:**
1. **Portfolio / sales asset** — proof of the "AI automation" service, framed as an EVRT demo.
2. **Reusable template** — swap the company name, rates, and service list to resell to any
   home-service business ($ per install).

## Files
- `index.html` — the entire app (self-contained: HTML + CSS + JS, no dependencies).

## Run locally
```
cd ai-estimate-assistant
python -m http.server 8093
# open http://localhost:8093
```

## Deploy to a real domain
It's a static site — deploy anywhere:
- **Cloudflare Pages** (same as the fitment finder): connect this folder/repo → add a custom
  domain (e.g. `assistant.evrtdev.com`). Free.
- **Vercel / Netlify**: drag-drop the folder or connect the repo.

## Customize per client (turn the demo into a paid install)
In the `<script>` at the bottom of `index.html`:
- **Company name:** search for `Summit Exteriors` → replace.
- **Services & pricing:** edit the `RATES` object (base price ranges) and `SIZE` / `ISSUE`
  multipliers. Numbers are transparent and easy to tune per market.
- **Lead delivery (production):** the confirm step has a marked "Upgrade seam." POST the
  `lead` object to a webhook, CRM, or SMS/email service (e.g. Zapier/Make → Twilio + email)
  so every booking is texted + emailed to the owner instantly.

## Real-LLM upgrade (optional)
`const AI_ENDPOINT = null;` at the top is the seam. Point it at a serverless proxy
(Cloudflare Worker / Vercel function holding the API key) to make replies fully generative
while keeping the quote + booking logic. The rule-based flow ships today with zero cost/keys.

---
Built by [EVRT](https://evrtdev.com) · St. Louis, MO
