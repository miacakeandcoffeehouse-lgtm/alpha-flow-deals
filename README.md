# Alpha Flow Deals

**Text it after you buy. It checks whether a price drop is worth asking the retailer about.**

Alpha Flow Deals is an iMessage agent built with Keiki and Monid for the Monid × Keiki hackathon. A customer describes what they bought in ordinary language — no product link, SKU or photo required to start. The agent checks the price and the retailer's policy, then separates two cases that look identical on a deal site:

- the retailer itself dropped the price after purchase, which may qualify for a price adjustment inside the return window;
- another seller is cheaper, which does not automatically qualify under the original retailer's policy.

## Demo

The 34-second demo is a live iMessage conversation on Keiki's shared line, labelled on screen as a synthetic purchase with synthetic prices.

- Best Buy itself drops the same item from 249 US$ to 219 US$: the agent identifies a possible **30 US$ pre-tax** price adjustment within the return window.
- Only Amazon drops to 219 US$ after purchase: the agent says Best Buy will not adjust for a competitor drop, and gives the return-and-rebuy option instead.

No real purchase was made, and no refund was requested or received. The retailer decides.

Comparison target: Receipt Weasel, from 4.99 US$/month after a 60-day trial. This entry does not claim to have replaced that subscription yet.

## What it does

- Answers in the customer's language and market, across everyday categories — groceries, baby and family, beauty, home, pets, education, transport, local services and technology.
- Starts from the customer's words. It does not demand a link, SKU or photo before searching.
- Compares the final payable price, not only the headline discount: eligible store/platform vouchers, shipping, taxes and fees are included in the arithmetic; points and later cashback are shown separately.
- Labels product, shop, search and map links by type, with the check time in the customer's timezone.
- For a physical store or local service, it only sends a Google Maps profile/directions link when the exact branch is verified. If it cannot verify the branch, it omits the guessed link and says so in plain language, without internal technical terms.
- Says "not verified" instead of inventing a price, code, expiry, rating or branch.
- Stops retrying a tool that is not working instead of looping, and grounds price/deal/place claims in a retrieved source or says they are not verified.

## How Monid is used

Monid is used through Keiki's integrated access, under the arrangement confirmed by Keiki. Per-run Monid receipts are not exposed in the Keiki dashboard under this arrangement.

## Evidence in this repo

- `demo/transcript.md` — redacted transcript of the two demo turns.
- `evidence/improvement-log.md` — defects found in real testing, the rule added for each, and the regression result.

## Honest limits

- Automatic price watching and proactive alerts are not claimed as proven on a real channel yet.
- Interactive app cards are not claimed on the shared line. The demo uses text that works there.
- WhatsApp and Telegram are not claimed as connected.
- Prices and reply speed vary by market and source. The demo answer is the answer from the recorded run, not a standing price promise.

## Repository contents

- `README.md` — this file.
- `demo/transcript.md` — redacted demo transcript.
- `evidence/improvement-log.md` — improvement log.
- `LICENSE` — all rights reserved; hackathon judges/organizers may copy locally and run the replay unchanged for evaluation only.
