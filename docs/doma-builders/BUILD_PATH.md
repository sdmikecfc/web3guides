# From first screen to a real Doma product

**A practical learning path, using a domain auction house as the worked example.**

[Choose a product idea](README.md#ten-businesses-worth-exploring) · [Evidence and sources](SOURCES.md) · [Share on Discord](DISCORD_POST.md)

You do not need to learn all of web development first. Learn the next skill by using it in your product. Keep the full ambition, but make each release small enough to finish and test.

This is a build workbook, not a ready-made auction implementation. The app structure below is a suggested design. The Doma integrations must come from current official documentation.

## The path

| Stage | What you build | What you learn | Move on when |
|---|---|---|---|
| 1 | A one-page product brief | Users, rules and money flows | Someone else can explain the product |
| 2 | A local app you can change | Files, pages, terminal and Git | You can edit a heading and restart it |
| 3 | One real domain card | API reads and blockchain evidence | Its data matches the source |
| 4 | One simulated auction | State, persistence and competing actions | Two bidders can finish the full journey |
| 5 | A tested settlement flow | Wallets, signatures, contracts and receipts | Test assets, proceeds and refunds reconcile |
| 6 | A small reviewed pilot | Operations, support and customer feedback | Real users complete the flow reliably |
| 7 | A growing marketplace | Pricing, retention and scaling | Measured demand justifies the next feature |

For your first session, aim to finish stages 1 and 2. Your next goal is one real data read. There is no fixed promise that a money-handling product takes a weekend.

## 1. Write the rules before asking AI to build

Draft this brief in a note first. After creating the project in stage 2, save it as `BRIEF.md` at the new project root:

```text
User: A domain owner and a buyer looking for that type of name.
Problem: [What is difficult about selling/buying today?]
First product: One timed auction format for eligible domain NFTs.
Payment: One verified asset. State its chain and contract.
Rules: Reserve, bid increments, closing time, late bids and cancellation.
Money: Who holds bids, who can withdraw, refunds and the platform fee.
Success: Seller receives proceeds; buyer receives the domain; funds reconcile.
Outside release one: [For example, rentals and multiple payment assets.]
```

Talk to a few potential sellers and buyers. Ask what they use today and what would make them try your version. Get one owner interested in supplying a suitable domain and a few people willing to test.

**Ask AI:** “Read this brief. Find missing decisions and walk through one sale, one failed sale and one refund. Do not choose financial rules silently.”

**Check:** you can explain every movement of the domain and payment tokens without referring to a screen design.

## 2. Set up one project and learn to run it

Choose one coding tool: [Claude Code](https://claude.com/product/claude-code), [Codex](https://chatgpt.com/codex) or [Cursor](https://cursor.com). Give it a dedicated project folder. Use GitHub for the source history.

One practical stack is Next.js with TypeScript for pages and server routes, adding a database such as Supabase when persistence is needed. Other stacks work; keep one while learning.

For this path, install a Node.js version supported by the [current Next.js requirements](https://nextjs.org/docs/app/getting-started/installation). Open a terminal in a parent folder for **new projects**, then run:

```sh
npx create-next-app@latest doma-auction-house --ts --eslint --app --src-dir --use-npm
cd doma-auction-house
npm run dev
```

Answer any remaining setup prompts and open the local address printed by the terminal. These are starter commands, not Doma integration commands. [Official CLI options](https://nextjs.org/docs/app/api-reference/cli/create-next-app)

Have AI change the heading in `src/app/page.tsx`. Stop the server with Ctrl+C, restart it and confirm your change remains. Ask it to explain the files it changed.

Create a GitHub repository and save the working starter using your coding tool's Git controls. Check the proposed files before publishing: no keys, `.env.local`, wallet secrets or private records. Keep the lockfile so collaborators install the same dependency versions.

Add four short working documents:

| File | Keep here |
|---|---|
| `BRIEF.md` | Product rules and scope |
| `DECISIONS.md` | Decisions and why you made them |
| `INTEGRATIONS.md` | Exact source links, versions, networks and unverified assumptions |
| `CHECKS.md` | What works, how to repeat the check and what is still simulated |

**Check:** you can run the app, change one thing, find the change in Git and restart. You do not need a wallet yet.

## 3. Read one real domain from Doma

Start with the [Doma docs](https://docs.doma.xyz), [skill references](https://github.com/d3-inc/doma-skill) and [Orderbook documentation](https://docs.doma.xyz/api-reference/orderbook-api). The optional skill installation command is:

```sh
npx skills add d3-inc/doma-skill
```

Read its permissions. A skill can include actions that move funds; installing it does not authorize those actions. Never put a seed phrase or private key in chat.

**Do this:**

1. Choose one domain record on the intended network. Ask AI to identify its exact NFT contract and token ID from official data.
2. Ask it to find the documented read operation and show the source link and expected fields before coding. If an API key is required, obtain your own through the Doma app and keep it in server-only environment configuration.
3. Add a server-side adapter, for example `src/lib/doma.ts`. This is your file, not a claimed Doma SDK interface. Keep external field names and conversions there.
4. Display the domain name, chain, contract/token ID, ownership information, expiry and the time checked. Only show values the source actually supplies or you independently verify.
5. Compare available ownership/transaction evidence with the [Doma explorer](https://explorer.doma.xyz); compare domain expiry/capabilities with the authoritative domain record. Explain any difference instead of guessing.
6. Test a missing domain and an API failure. Show “unavailable,” not invented ownership or a zero value.

**Ask AI:** “Implement one read-only domain card. Cite the exact integration, record the verified response shape, and explain how I can check it. No wallet transaction or invented endpoint.”

**Check:** you can point to the evidence behind each real value. Sample records remain visibly labelled as samples.

## 4. Build the complete auction with simulated funds

Now learn how a product changes over time. Build a seller view, bidder view, bid history and closing result. Use a seller and two simulated bidders.

Put auction and bid records behind server routes and persist them in a development database. Give each intended bid a stable ID, reused on retries and duplicate submissions. Enforce that ID only once with a database uniqueness rule and an atomic write: the bid and its balance changes succeed together or neither does. Decide competing bid order atomically on the server, not separately in each browser. The database stores the simulated auction; it does not prove real funds are reserved.

Write down states such as draft, open, ended without sale, awaiting settlement, settled and cancelled. Record which transitions your chosen rules allow. Track refunds separately when a bid creates a refundable balance.

**Run these journeys:**

- A bids, B outbids, the auction closes and the winner is recorded.
- A rejected or late bid does not change the result.
- No qualifying bid produces a no-sale outcome.
- Two near-simultaneous bids produce one consistent history.
- Refresh, restart and duplicate submission preserve the same result.

**Ask AI:** “Build and test these journeys using simulated balances. Show which checks prove concurrency, persistence and duplicate protection. Keep simulated bids away from real listings.”

**Check:** another person can finish the auction without your instructions. You can explain what happens to every simulated bid.

## 5. Replace simulation with proven settlement

This is where a marketplace needs more than screens. Doma documents listings and offers; that does not establish a complete highest-bid auction system. A signature, displayed balance or database bid is not reserved money.

Ask AI to produce a **settlement design** answering:

- How is the seller's NFT committed, and what prevents it being sold elsewhere?
- How are bids funded, replaced and refunded?
- What enforces the deadline, reserve and winner?
- Who submits closing transactions if everyone closes their browser?
- What happens if payment or NFT transfer cannot complete?
- How are seller proceeds, fees and withdrawals accounted for?

Map each answer to an existing verified contract feature or custom code. Unsupported features need implementation and experienced review, not an invented SDK method.

Use a local test chain or verified supported test deployment first. Clearly label mock NFTs: they test your auction mechanics but do not prove Doma domain transfers work. Separately verify actual domain permissions, expiry and transfer restrictions.

Implement the agreed design in small steps:

1. Connect a test wallet and display its address and network. Add verified wallet sign-in if server accounts need it; a login signature does not authorize a payment.
2. Prove the test NFT and bid currency can enter and leave the chosen escrow under its rules. Inspect balances and ownership after each transaction.
3. Add one funded bid, then a replacement bid and the earlier bidder's refund path.
4. Add deadline enforcement and settlement, then the no-sale and withdrawal paths. Test each before attaching the polished interface.
5. Add a worker that notices auctions needing settlement and records confirmed outcomes. Restart it mid-job and prove it resumes without executing the same action twice. An ordinary script can run this; an AI session is not required on every tick.

Test funded bidding, an outbid refund, permitted cancellation, closing, no sale and withdrawal. Repeat after a timeout, refresh and worker restart. Check receipts and resulting balances, not just a green success message. Do not automatically submit another payment when the first result is unknown.

**Check:** for each test, account for funds received as seller proceeds, fees, refunds or amounts still reserved. Confirm the NFT's final owner. Have an experienced reviewer examine value-moving code before real funds.

## 6. Run a small pilot and charge for a useful service

Start with cooperating sellers, one supported payment asset and a limited set of auctions. Set transaction limits you can support. Review the requirements that apply to your actual service and launch locations; real-money predictions and lending need specialist attention.

Prepare a short operating guide: how users report problems, how you find an unresolved transaction, how withdrawals continue during an interface outage, and who can pause new activity. A pause should not silently trap existing funds.

Show testers the complete fee before they agree. Track completed sales, failed settlements, refund delays and support time. Ask where they hesitated and whether they would use it again.

**Check:** completed transactions reconcile, unresolved cases are visible, and someone other than the developer can follow the recovery instructions.

## 7. Grow from evidence into the larger platform

| What you observe | What to build next |
|---|---|
| Buyers return but cannot find suitable names | Categories, search and saved watches |
| Sellers complete sales and want more listings | Bulk tools and seller accounts |
| Communities ask to run their own auctions | Branded storefronts and paid organizer tools |
| Users request another payment asset | Verify its behavior and settlement support before adding it |
| Reads are slow or expensive | Index confirmed events, cache verified history and measure improvements |
| Support repeats the same problem | Fix the flow and publish a recovery guide |

Measure returning buyers, successful sellers, completed auctions and **fees actually earned minus hosting, data, support and other costs**. Trading volume alone is not your revenue. Keep unsettled funds, deposits and backing reserves out of it.

Save each working milestone before adding the next. Use issues for small tasks with acceptance checks. Keep the product brief current so a new AI session or teammate can continue without guessing.

## Apply the same path to other big ideas

| Project | First working loop | Next milestone | Evidence before expansion |
|---|---|---|---|
| **Prediction market** | One question, two outcomes and simulated positions | Funded test market with defined resolution, disputes and cancellation | Correct and disputed outcomes both settle; payouts and refunds reconcile; result source and legal route are reviewed |
| **Community arcade** | One game people replay with no rewards | Server-verified competition, then one cosmetic or funded prize flow | Browser score tampering fails; purchases deliver once; repeat players want another round |
| **Redeemable collectibles** | Display an item and its exact contents | Test deposit → mint → transfer → redeem | Reserves cover claims; only the current owner redeems; no double redemption |

These are separate milestones. A simulated prediction pool is not yet an exchange. A database prize balance is not funded escrow. A collectible picture is not a redeemable claim.

## How to work with AI without losing the thread

**You own:** product rules, priorities, customer conversations and release decisions. **AI helps with:** source discovery, explanation, implementation and testing. **An experienced reviewer checks:** contracts and security-sensitive assumptions before they control real value.

If several people or AI agents help, assign ownership of specific files and keep one shared brief. Agree on the data passed between the interface, server and contracts before building them independently. Save the working version and review changes together before merging.

Use this at every milestone:

> Read BRIEF.md, DECISIONS.md, INTEGRATIONS.md and CHECKS.md. Work on milestone [number] only. Explain the next unfamiliar concept in plain language. Cite the official source for each integration. Implement the milestone and test its failure paths. Tell me what changed, how I can verify it, what is simulated and what remains unverified. Update the working documents. Do not change product rules or move funds without my instruction.

After each milestone, explain one part back in your own words. If you cannot explain what happens after a failed payment or who controls a deposited token, ask AI to draw that flow before continuing.

That is how the project and your ability grow together: each finished piece gives you working code, evidence and one more system you understand.
