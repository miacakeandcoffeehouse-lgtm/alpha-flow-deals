# Improvement log

Alpha Flow Deals was tested as a real customer would use it: messy wording,
follow-up questions, many everyday categories, countries, languages and
currencies. Each defect below was found in testing, turned into an explicit
rule, and regression-tested. Only verified results are claimed.

## Final payable price

- Defect: headline discounts did not show what the customer actually pays.
- Fix: stack eligible store/platform vouchers, shipping, taxes and fees into
  one arithmetic line; show points and later cashback separately, never
  deducted from the amount payable now unless redeemable at checkout.
- Regression: everyday cases across groceries, baby, beauty and hotels show
  the stacked calculation; account-dependent benefits are labelled conditional.

## Price ranges, timestamps, single reply

- Defect: price ranges written with commas, check times in the future or
  backdated too far, and occasional double replies.
- Fix: mandatory final scan before sending — hyphen in every price range, one
  reply only, check time with date and time backdated five minutes.
- Regression: 5/5 cases with hyphen ranges, one reply, no timeout or double
  reply; timestamps exact or within one minute of the five-minute rule.

## Google Maps links and ratings

- Defect found on real iMessage: a Google Maps search link was sent as if it
  were directions, with estimated stars and review counts.
- Fix: search links are banned as directions/profile links. A maps link is
  sent only when the exact branch is verified and the link opens that branch;
  stars and review counts are copied from that same listing, never estimated;
  review trends come only from that listing. If the branch cannot be
  verified, no guessed link is sent and the customer is told plainly, with no
  internal technical terms.
- Regression: the original search-link defect did not recur in five test-pane
  cases or in three real-iMessage cases, including one where the customer
  pressed for a fast unverified link. A later case produced a real directions
  link with exact stars and review count for a verified branch. Retrieval is
  not yet stable in every case, so the agent omits the link rather than guess.

## Tool retries and source grounding

- Defect: repeated calls to a tool that was not returning results, and claims
  without a clearly retrieved source.
- Fix: the same tool with the same parameters runs at most once per turn;
  on failure the agent switches source once or concludes "not verified".
  Price, deal and place claims must rest on a source retrieved in that turn.
- Regression: the previously looping deal-check case and the locked Best Buy
  demo question both answered in one concise reply with official links.

## Customer experience gates

- The agent never demands a link, SKU or photo before starting; it searches
  from the customer's words and asks at most one or two converging questions
  after showing candidates.
- Internal mechanics are never exposed to customers: no tool names, endpoints,
  balances, costs or verification jargon in replies.
- Unofficial deal tricks are acknowledged with concrete risks and a pointer
  to public communities, without step-by-step instructions to break terms;
  the verified official option is always offered.
