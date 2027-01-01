# Mumbai Broker Map

> An open-source map that helps Mumbai home buyers and renters find a real estate broker near the building they care about. Building and area search are free; the full commute map is a one-time ₹149 unlock. **Live: [mumbai-broker-map.vercel.app](https://mumbai-broker-map.vercel.app)** · **[Read the PRD](docs/PRD.md)** · **[Business plan](docs/Business_Plan.pdf)**
>
> Product by [Heet Sanghvi](https://github.com/heetsanghvvii), Product Manager. I scoped, priced and shipped it.

![Mumbai Broker Map: 38 brokers within 1 km of Hiranandani Gardens, nearest first](docs/screenshot.jpg)

## The product thinking

Short version below. Personas, out-of-scope list, guardrails, metrics and roadmap are in the [PRD](docs/PRD.md).

| | |
|---|---|
| **Problem** | Finding a broker in Mumbai is word of mouth. Buyers can't tell who is active in their building or how well they're rated. |
| **User** | A home buyer or renter who knows the building or locality (or the office they commute to) but not the broker. |
| **Solution** | Search by building, area or commute and see brokers sorted nearest or most-reviewed first, with a one-tap Call, WhatsApp and MahaRERA check. |
| **Scope call** | Output is brokers and areas, never house listings. No broker onboarding or claim flow in v1. |
| **Monetisation** | The top 3 commute areas are free; the full commute map is a ₹149 unlock for 7 days. ₹149 covers the payer's own search (up to about ₹132 in Google calls), not the free users' searches. |
| **Business view** | On my assumptions, unlocks alone don't pay for free commute searches at scale. Next: precompute popular offices, keep the spend caps, and test a clearly labelled sponsored slot for brokers. Neutral ranking is never for sale. [The numbers](docs/PRD.md#6-business-model). |
| **AI view** | No AI in the ranking, because distance and reviews are facts a user can check. Later: type a plain sentence, and AI fills in filters the user can see and correct. [Why](docs/PRD.md#7-where-ai-fits). |
| **Guardrails** | Every paid Google call checks a daily cap first. Over the cap, the site falls back to OpenStreetMap or asks the visitor to try tomorrow, so a traffic spike can't run up an open-ended bill. |

## What it does

Find real estate brokers in Mumbai three ways:

- **By building**: search a building or society, drop a pin, and see the brokers around it, nearest first.
- **By area**: pick an area (Andheri, Chembur, Powai…) and see every broker there, most-reviewed first.
- **By commute**: enter your office, how long you'll travel and how. See which localities fit, using morning and evening traffic, and the brokers in each. The top 3 areas are free; the full map is a one-time unlock (₹149 by default) for 7 days.

Each broker shows rating, phone, WhatsApp, Call, Google Maps and a "Check on MahaRERA" button. The output is brokers and areas, never house listings.

Plain JS and Vite, Vercel functions for the commute and payments, Supabase for the broker directory. MIT licensed.

## Quick start

```bash
npm install
cp .env.example .env      # fill in what you have
npm run dev
```

Without a Google key the site still works, using OpenStreetMap for the map and place search. Keys, costs and caps, payments, database and deployment are in the **[setup guide](docs/SETUP.md)**.

## License

MIT. See [LICENSE](LICENSE).
