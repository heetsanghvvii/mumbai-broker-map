# PRD: Mumbai Broker Map

**Owner:** Heet Sanghvi (Product) · **Status:** Live, v1 · **Link:** [mumbai-broker-map.vercel.app](https://mumbai-broker-map.vercel.app)

## 1. Problem

Buying or renting a home in Mumbai almost always goes through a local broker. Buyers find them by word of mouth or by walking into whichever office is nearest. They can't easily see:

- which brokers actually work around the building they want,
- how other customers rate them,
- whether the broker is registered with MahaRERA.

Listing portals answer "which flats are for sale?", not "who should I call about this building?".

## 2. Users

| Persona | Job to be done |
|---|---|
| **Building-first buyer** | "I know the society I want. Who are the brokers around it?" |
| **Area-first buyer** | "I'm looking in Powai or Chembur. Who are the best-reviewed brokers there?" |
| **Commute-first buyer** | "My office is in BKC and I'll travel 40 minutes max. Which areas fit, and who do I call there?" |

## 3. Key insight

People search by **place**, not by broker name. So every entry point starts from a place and ends at a short, ranked list of people to call.

## 4. Solution (v1 scope)

| Entry point | What the user does | What they get |
|---|---|---|
| **By building** | Search a building, drop a pin | Brokers within 1, 2 or 3 km, nearest first |
| **By area** | Pick one of 52 areas | Every broker there, most-reviewed first |
| **By commute** | Enter office, max time and travel modes | Areas that fit, using morning and evening traffic, plus their brokers |

Every broker card: rating, review count, distance, **Call**, **WhatsApp**, **Google Maps** and **Check on MahaRERA**.

## 5. Out of scope (and why)

| Cut | Reason |
|---|---|
| House listings | Crowded market, and it would turn a neutral directory into a portal |
| Broker sign-up, claims or "verified" badges | Needs a sales and ops team; v1 tests demand from buyers first |
| Accounts and logins | Friction before value; nothing needs saving yet |
| Native app | The web works on every phone and ships in days |

## 6. Business model

- **Free:** building search, area search, and the top 3 commute areas.
- **Paid:** the full commute map, **₹149 one-time for 7 days**, for one office.
- **Why ₹149:** an uncached search across all three travel modes costs up to about **₹132** in Google Routes calls. ₹149 covers one such search for the person paying. It does not cover the searches of everyone who uses the free preview.

### Unit economics

**Every number in this table is an assumption, not a result.** It models one month with enough budget to serve every search.

| Step | Assumption | Monthly figure |
|---|---|---|
| Visitors | | 10,000 |
| Run one commute search | 20% | 2,000 |
| Served from cache at no cost | 60% | 1,200 |
| Uncached searches | 40% | 800 |
| **Worst-case Google cost** | 800 x about ₹132 | **₹1,05,600** |
| Searchers who pay | 3% | 60 |
| **Unlock revenue** | 60 x ₹149 | **₹8,940** |
| **Gap** | | **₹96,660** |

What this tells me:

- **The unlock is not the whole business.** To cover that cost alone, about 709 people would have to pay, or 35% of searchers. That isn't a realistic plan.
- **₹1,05,600 is the high end.** It is before Google's monthly free usage, which would take off roughly ₹10,000. A free search also usually runs car and train only, at about ₹66.
- **Cache rate matters more than price.** At 90% cached instead of 60%, the same traffic costs ₹26,400.
- Revenue is before tax and payment fees.

### What the live product does today

The daily caps mean the bill above cannot happen now. They allow roughly 3 new car searches and 6 new train searches a day on the free tier, for a full 25-area search. At list prices, all the commute caps together top out near ₹51,000 a month, before free usage.

So the risk today is not a large bill. It is **turning people away**: at the traffic modelled above, most uncached free searches would hit the cap. Growth needs cheaper searches or another source of revenue before the caps can be raised.

### Plan

1. **Precompute popular offices** (BKC, Powai, Lower Parel) at common office hours, so the most likely searches cost nothing extra. The cache only matches the same hours and the same set of areas, so it needs standard options to work well. Check Google's caching terms first.
2. **Keep the spend caps.** Raise them only when revenue covers the increase.
3. **Test a broker-side featured slot** at ₹999 a month, clearly labelled "Sponsored" and shown apart from the results. About 97 brokers, or 6.5% of the 1,500 listed, would close the modelled gap with no other change. At a 90% cache rate it would take about 18.

**Neutral ranking is never for sale.** Nearest first and most-reviewed first stay the same whoever pays.

**Stop rule:** if fewer than 1% of commute searchers have paid after 500 searches, the commute map is a free hook, not a product. I would stop working on the unlock and move to broker-side revenue.

## 7. Where AI fits

| Decision | Reason |
|---|---|
| **No AI in ranking** | Distance and review counts are facts a user can check. An AI score would be harder to explain and easier to distrust, especially next to a sponsored slot. |
| **Later: plain-language search** | "2BHK near BKC, 40 minutes" becomes office: BKC, travel time: 40 minutes. The filters are shown before the search runs, so the user can correct a wrong guess. |
| **Say what wasn't used** | The product has no listings, so "2BHK" can't filter anything. The search should say so, and could carry it into the WhatsApp message to the broker. |

The test for plain-language search is whether it beats the form. If most people have to correct the filters, the form stays.

## 8. Guardrails

| Risk | Guardrail |
|---|---|
| A traffic spike creates a large Google bill | Every billable call checks a daily cap first; over the cap, the map falls back to OpenStreetMap or asks the user to try tomorrow |
| Free users drain the commute budget | 5 free commute searches per day per visitor, top 3 results only, and a separate, smaller daily cap for free searches than for paid ones |
| Repeat searches cost money every time | Commute results are reused for 7 days when the ~1 km office cell, travel mode, office hours and set of areas all match |
| Buyers trust a bad broker | One-tap MahaRERA check on every card; the product shows ratings, it doesn't endorse |
| Paid placement erodes trust | Sponsored slots, if tested, are labelled and kept out of the ranking |

## 9. Success metrics

These are the metrics I set for v1. Numbers will be added once there's enough traffic to read them.

| Type | Metric |
|---|---|
| **North star** | Broker contacts per week (taps on Call or WhatsApp) |
| Activation | % of visitors who run at least one search |
| Engagement | Searches per visitor; % using the commute tab |
| Monetisation | Free-to-paid conversion on commute; revenue per paid unlock vs Google cost; share of searches served from cache; searches turned away by a cap |
| Quality | Share of searches that return 5+ brokers |

## 10. Data

1,500+ brokers across 52 Mumbai areas, each with location, area (by PIN code), rating and reviews.

## 11. Roadmap

1. Basic analytics, so the metrics, assumptions and stop rule above can be read.
2. Precompute commute times for popular offices.
3. Online payments (Razorpay) to replace the manual UPI approval desk.
4. Test the labelled sponsored slot with brokers.
5. More areas and brokers.
6. Plain-language search, once the basics are measured.

## 12. Open questions

- Will buyers pay for commute insight, or is it a free hook? The stop rule in section 6 decides.
- Will brokers pay ₹999 a month to be featured, if the ranking itself can't be bought?
- How many commute searches repeat the same few offices? That decides how far precomputing helps.
