# What could you build on Doma?

**Auction houses. Prediction markets. Games. Lending. Products that give domains and domain tokens something useful to do.**

Research reviewed December 2, 2026. [Sources and verification notes](SOURCES.md) · [Discord post](DISCORD_POST.md)

Doma gives builders two interesting ingredients: internet domains represented on-chain, and fractional domain tokens people can bring into applications. Build places where people use those assets: bid on a domain, buy one together, back a project, play a game or launch a site.

AI can help build those products. Start with one auction, one market or one game. A small first release can still be part of an ambitious idea.

## Ten businesses worth exploring

These are **proposed Doma applications**, not claims that these services already exist on Doma. Examples elsewhere demonstrate the category, not demand or revenue here.

| Idea | What people come to do | How a builder could earn | What the assets do |
|---|---|---|---|
| **1. Domain auction house** | Buy and sell domains in timed auctions | Sale commission, seller tools | Ownership NFTs are sold; supported fractions could be agreed payment |
| **2. Prediction market** | Take a position on an event's outcome | Trading or settlement fees | One selected token backs a market and its payouts |
| **3. Domain lending market** | Borrow against a domain instead of selling it | Loan setup or servicing fees | The ownership NFT secures a loan |
| **4. Peer-to-peer token desk** | Trade a block of tokens at an agreed price | Completed-trade fee | Fractions exchange directly between counterparties |
| **5. Community arcade and leagues** | Play games and compete for their community | Hosted seasons, cosmetics, game sales | Tokens buy content, unlock benefits and fund prizes |
| **6. Redeemable collectibles** | Collect, trade or redeem token-filled items | Creation, marketplace or redemption fees | Exact token quantities back each collectible |
| **7. Domain buyout clubs** | Pool funds to acquire a whole domain | Successful acquisition fee, group tools | Doma buyout proceeds go to existing fractional holders |
| **8. Domain rental market** | Use a domain without buying it | Rental commission, management fees | Owner grants agreed usage rights; accepted tokens pay rent |
| **9. Subdomain storefronts** | Claim an address and launch a site, shop or agent | Hosting, setup, themes | Parent-domain fractions are staked through Doma's supported flow |
| **10. Community crowdfunding** | Fund an app, event or creative project | Successful campaign fee, creator tools | Tokens fund work and purchase defined supporter rewards |

**My strongest directions:** an auction house for a clear commercial product; an arcade for participation and repeat visits; prediction markets for a more demanding flagship. Subdomain storefronts have the clearest existing Doma-specific token utility.

## 1. Domain auction house

**The idea:** owners sell domains through timed auctions, reserve prices and instant purchases. Buyers browse by category, watch names and compete for the ones they want.

**Example:** an owner lists a gaming domain for a weekend auction. Buyers see the verified domain, expiry, terms, current bid and closing time. The winner pays and receives the ownership NFT through a supported transfer flow.

**Token utility:** the domain ownership NFT is the sale asset. A seller could choose an approved fractional token as payment if the settlement system supports it. Each auction uses one stated payment asset. Holding fractions alone does not buy control of the domain.

**Builder revenue:** a disclosed fee on completed sales, paid seller tools and clearly labelled featured listings. Account for any underlying marketplace fees separately.

**First release:** curated domains, one auction format and one payment asset. One auction someone can finish is more useful than a directory of hypothetical listings.

**Doma fit:** the Orderbook API and SDK document listings, offers and supported currencies. Timed highest-bid auctions still need bidding, funding, refunds and closing logic. An expiring listing is not an auction engine. Check renewal and transfer restrictions. [Orderbook API](https://docs.doma.xyz/api-reference/orderbook-api), [SDK](https://unpkg.com/@doma-protocol/orderbook-sdk@0.1.8/README.md)

**Ask your AI:**

> Prototype a Doma domain auction house, including listing, bidding, outbid, cancellation, closing and failed settlement. Map existing SDK features against custom auction logic. Start with one payment asset and simulated bids. Do not imply a timer alone transfers a domain.

## 2. Prediction market

**The idea:** people take positions on questions with a clear answer and deadline. A full market lets people trade those positions before the result, then redeem the winning side.

**Example:** “Will Team A win Saturday's final?” Questions about domain auctions or launches are another possibility, but an event that traders can influence needs particular care.

**Token utility:** one approved domain token can back a market, with positions and payouts measured in that token. A market funded in community tokens pays community tokens, not a guaranteed dollar value. Keep unrelated token markets separate unless conversion rules are explicit.

**Builder revenue:** a visible trading fee, a settlement fee for a pooled format, or sponsored markets. A fee needs real participation to generate revenue.

**First release:** a few curated questions with simulated funds, explicit evidence sources and a complete dispute/cancellation flow. A two-sided prediction pool is smaller than a tradable market, but should be described as a pool, not a full exchange.

**Doma fit:** collateral, trading, outcome reporting and disputes require custom integration. Polymarket provides a model for predefined rules and result resolution; its infrastructure is not automatically available on Doma. Doma-compatible oracle support remains unverified. Do not settle a price market from one easily manipulated trade in a thin pool. [Polymarket resolution](https://docs.polymarket.com/concepts/resolution)

**Ask your AI:**

> Prototype YES/NO markets with simulated balances. Show the exact evidence source, cutoff, payout asset, cancellation rule and dispute route. Explain how payouts remain funded. Identify the contracts, result-resolution infrastructure and launch review needed before using real funds.

## 3. Domain lending market

**The idea:** an owner needs funds but wants to keep their domain. Lenders offer a loan with an agreed repayment amount and due date. The domain is held as collateral.

**Token utility:** start with eligible whole-domain NFTs as collateral. Selected fractional tokens could support a later lending product, but that requires its own valuation and risk design.

**Builder revenue:** disclosed loan setup or servicing fees. The lender's interest is not automatically platform revenue.

**First release:** fixed-term offers for a curated set of domains. Borrower and lender agree on value. That specific model does not need an automatic pool-price liquidation system.

**Doma fit:** escrow must be able to receive, retain and transfer the domain. Define renewal costs, permitted DNS use, repayment and default. NFTfi illustrates fixed-term NFT lending: repay to recover the collateral; default can mean losing it. This is a model to study, not a verified Doma integration. [NFTfi introduction](https://docs.nftfi.com/overview/introduction), [repayment and default](https://docs.nftfi.com/borrow/repaying-a-loan)

**Ask your AI:**

> Prototype fixed-term loans backed by eligible Doma domain NFTs. Show principal, total repayment, fees, due date, renewal duties and default consequences. Separate offer discovery from escrow. Verify transfer permissions and domain lifecycle restrictions before proposing a live contract.

## 4. Peer-to-peer token desk

**The idea:** someone wants to sell a sizeable block of domain tokens. They post a price or request quotes from buyers instead of immediately selling into a pool.

**Example:** “Sell this quantity of SOFTWARE.ai for this amount of the agreed payment token.” A buyer accepts the complete lot, fee and expiry. Both assets exchange together.

**Token utility:** domain tokens are the assets traded. A direct counterparty fill does not itself consume pool liquidity. It does not guarantee a buyer, a better price or no later price impact.

**Builder revenue:** a completed-trade fee and tools for communities managing recurring allocations or rewards.

**First release:** full-lot offers for a few verified tokens. Add partial fills and competing quotes later.

**Doma fit:** signed offers, cancellation, expiry and atomic settlement are needed. Atomic means both sides exchange or neither does. UniswapX demonstrates signed orders and competing fillers; its deployment and liquidity cannot simply be assumed on Doma. [UniswapX overview](https://developers.uniswap.org/docs/liquidity/uniswapx/overview)

**Ask your AI:**

> Design a Doma token deal board with fixed-size offers, expiry and a transparent fee. Simulate acceptance and cancellation. Require both assets to settle together. Sending tokens to a counterparty first is not escrow.

## 5. Community arcade and leagues

**The idea:** a shared home for games where domain communities bring teams, themes and rewards. Creators can host seasons without rebuilding accounts, tournaments and payments each time.

**Example:** domain-themed racing teams, a puzzle league, or a kitchen game where communities commission rooms and ingredients. Players return for the game and their team.

**Token utility:** spend tokens on cosmetics or content, hold them to unlock a community room, or let projects fund tournament prizes. These are different mechanics. Buying a costume does not need to be a wager. Prize budgets must have an identified funding source.

**Builder revenue:** game and cosmetic sales, paid season hosting, sponsored events and creator revenue shares.

**First release:** one enjoyable game, two participating communities and one token-based feature.

**Doma fit:** build gameplay, reliable item delivery and verified competition results. Never accept a browser's claimed score as sufficient proof for a valuable prize. Gods Unchained's Conquest illustrates token-based entry and competition elsewhere; it is not a Doma integration or proof of operator profit. [Conquest example](https://portal.godsunchained.com/blog/new-game-mode-conquest)

**Ask your AI:**

> Design one replayable Doma community game and a season-hosting product around it. Separate gameplay, cosmetics, payments and prize funding. Explain how results are verified and why someone returns without a reward campaign. Start with a playable round and simulated payments.

## 6. Redeemable collectibles and packs

**The idea:** cards, characters or packs contain actual domain tokens. Collectors can keep an item, trade it or redeem it for its stated contents.

**Example:** an illustrated collection card holds exact quantities of two domain tokens. Redemption releases those quantities and consumes the claim.

**Token utility:** deposited tokens back the collectible. A rarity label or higher resale price does not increase that backing. A token basket is not a fixed-value savings product.

**Builder revenue:** a disclosed creation, marketplace or redemption fee. Backing reserves remain available for redemption; they are not operating income.

**First release:** fixed, visible contents and a working deposit-to-redemption journey. Random packs can follow with verified allocation, published odds and appropriate review.

**Doma fit:** this requires a vault, ownership-linked claims and reserve accounting. Charged Particles documented asset-containing NFTs elsewhere; that is a historical product analogue, not verified Doma support. [Charged Particles example](https://medium.com/charged-particles/charged-particles-v2-is-live-3d1cc2c7c7ad)

**Ask your AI:**

> Prototype a collectible backed by exact quantities of supported domain tokens. Show deposit, mint, transfer and redemption. Ensure only the current claim owner can redeem, reserves cover all claims and a claim cannot redeem twice. Start with visible contents and no promised fiat floor.

## 7. Domain buyout clubs

**The idea:** a group pools funds to acquire a specific domain, then manages its use or future sale under agreed rules.

**Token utility:** Doma documents a native buyout of a fractionalized domain NFT, paid in USDC.e, with existing fractions redeemable for their share of the proceeds. This gives a group-acquisition app a protocol foundation. It does not mean a few fraction holders can vote to take the domain.

**Builder revenue:** a fee after a successful acquisition and optional group-management tools.

**First release:** one target, a maximum purchase price, a deadline, failed-acquisition refunds and agreed custody. Begin with the protocol's required settlement asset. Accepting other tokens would need explicit conversion and updated quotes.

**Doma fit:** the documented buyout price considers a minimum floor, current fully diluted valuation and a time-weighted valuation. Verify the live contract quote and eligibility. Pooling contributions, making the purchase and managing the resulting NFT are additional application work. Contributors' rights must be defined, not inferred from a contribution receipt. [Doma fractionalization and buyouts](https://docs.doma.xyz/api-reference/doma-fractionalization), [Party's group-management pattern](https://docs.partydao.org/)

**Ask your AI:**

> Design a club that acquires one Doma domain through the documented buyout flow. Verify the required asset, quote, eligibility and redemption rules. Define contribution refunds, custody, renewal funding and group decisions. Do not invent automatic fractionalization or revenue rights for contributors.

## 8. Domain rental market

**The idea:** an owner rents out agreed use of a domain while keeping ownership. A business can use a name for a campaign, shop or service without buying it outright.

**Token utility:** the renter could pay in an accepted domain token. That is payment for a real service. It does not make unrelated fraction holders entitled to the rent.

**Builder revenue:** a rental commission or recurring management fee.

**First release:** one carefully defined usage right, a fixed term and a small set of cooperating owners. Show exactly what the renter can change and what happens at expiry.

**Doma fit:** programmable DNS documentation describes granular capabilities and synthetic rights, including leasing as a use case. That is not proof of an off-the-shelf rental contract. Verify delegation, expiry, revocation, renewal responsibilities and how records are restored before collecting rent. [Programmable DNS](https://docs.doma.xyz/programmable-dns), [record capability API](https://docs.doma.xyz/api-reference/doma-smart-contracts-api/evm-proxy-doma-record-api)

**Ask your AI:**

> Design a Doma domain rental marketplace. Define the precise right being rented and demonstrate grant, use, expiry and recovery with a cooperating owner. Verify deployed capability support. Do not assume a fraction holder can rent out the root domain or that rights expire automatically.

## 9. Subdomain storefronts

**The idea:** turn a participating domain into a neighbourhood of sites. Members claim addresses and launch shops, portfolios, community pages or AI agents.

**Token utility:** where the parent owner enables it, Doma documents staking parent-domain fractions to claim a subdomain NFT and configure its DNS. Unstaking releases the subdomain. [Official workflow](https://github.com/d3-inc/doma-skill/blob/main/references/subdomains.md)

**Builder revenue:** hosting, setup, themes, shop tools and support. The user's protocol stake is not your rental income.

**First release:** partner with one eligible parent domain and build a polished claim-to-launch flow for one site template.

**Doma fit:** combine availability checks, the documented staking flow, hosting and authorized DNS setup. This is distinct from renting an entire domain.

**Ask your AI:**

> Prototype a storefront where users claim a supported Doma subdomain and launch a shop or agent page. Check owner enablement, availability and stake requirements. Separate stake from hosting fees. Explain what happens to the address and website when the stake is released.

## 10. Community crowdfunding

**The idea:** a community funds a game, app, event or creative project. Campaigns explain the deliverable, funding goal, spending rules and supporter rewards.

**Token utility:** an accepted domain token funds the work. A target in tokens is not a guaranteed fiat budget. Rewards can be access, merchandise or another defined product rather than promised investment returns.

**Builder revenue:** a successful-funding fee and campaign-management tools. Campaign reserves and earned platform fees remain separate.

**First release:** one campaign asset, a deadline, clear reward tiers and a tested failure/refund path. If funding releases in stages, specify who approves each stage and handles disputes.

**Doma fit:** campaign escrow or a clearly disclosed direct-payment model, delivery tracking and refund rules are custom work. Juicebox demonstrates project funding and treasury rules elsewhere; it is not established as a Doma deployment. [Juicebox guide](https://docs.juicebox.money/user/)

**Ask your AI:**

> Prototype a Doma crowdfunding campaign with one token, a goal, deadline, delivery milestones and supporter rewards. Explain when funds become spendable and which failures produce refunds. A voluntary promise to refund is not guaranteed escrow.

## What Doma provides, and what you build

| Foundation | Enables | Does not automatically provide |
|---|---|---|
| Whole-domain NFTs and marketplace orders | Listings, offers and domain transfers | Every auction, loan or rental arrangement |
| Fractional tokens and documented buyouts | Trading and redemption under protocol rules | Root DNS control or guaranteed income for every holder |
| Launchpad and graduated pools | Trading at the supported stage | Unlimited liquidity or outside DEX interface support |
| Subdomain staking, where enabled | A claimable, usable subdomain | Hosting or whole-domain rental rights |
| APIs, RPC and MCP | Data, transaction evidence and supported agent actions | A complete app, result oracle or reliable recurring worker |

Doma mainnet is **97477**, testnet **97476**, with **ETH** for gas. Use exact contracts and integer token amounts. The official references distinguish launchpad tokens from successfully graduated Uniswap V3 markets. The Orderbook SDK concerns domain NFT listings and offers, not general fractional-token swaps. [Networks](https://github.com/d3-inc/doma-skill/blob/main/references/chains.md), [trading stages](https://github.com/d3-inc/doma-skill/blob/main/references/token-swaps.md)

We compared Ethereum/Base Uniswap, BNB Chain PancakeSwap, Solana Raydium and Base Aerodrome. Their trading infrastructure supports wider app ecosystems. The ideas here draw on several ecosystems; they are not all offered by every DEX or present on most chains. Product ideas transfer more easily than contracts, liquidity and integrations. [Cross-chain research](SOURCES.md#dex-protocols-across-chains)

## Build the product in small releases

1. **Choose one complete experience.** An auction someone can finish is a first product. A landing page is preparation for it.
2. **Find the first users.** Auctions need sellers and bidders; predictions need participation and credible results; games need people who enjoy playing. Validate both sides of a marketplace.
3. **Draw the asset flow.** What enters, who controls it, what users receive, your fee and the exit/refund path.
4. **Prototype with simulated funds.** Build success, cancellation, timeout and recovery. AI can help with screens, APIs and tests.
5. **Prove integrations one at a time.** Read official docs, inspect SDKs, verify contracts and compare real responses. Do not invent missing APIs, token rights or oracle deployments.
6. **Review the parts that control value.** Custom escrow, lending, prediction and redemption contracts need experienced security review. Real-money prediction, lending and random-pack launches also need jurisdiction-specific legal review.
7. **Launch narrowly.** One asset and a small group are enough to test a meaningful product. Expand once payment, withdrawal and recovery work.

Use this shared prompt before the idea-specific one:

> Help me build [product] on Doma for [users]. Read official references. Separate existing features, custom code and unknowns. Map the user journey, asset flow, fee and failure paths. Keep secrets out of client code and Git. Do not deploy contracts, move funds or change DNS without my instruction. Give me a testable first milestone, not just a landing page.

The official AI skill can provide Doma references in compatible tools:

```sh
npx skills add d3-inc/doma-skill
```

Read its prerequisites and permissions. The CLI can move funds and change DNS; installing a skill does not authorize those actions. Public reads do not need your main wallet's private key. Never put a seed phrase or signing key in chat.

## How we learned to build on Doma

- **Launch Wars:** used an official implementation to identify interfaces and addresses, then separated launchpad trading from graduated markets. Old versions and addresses need rechecking.
- **Model Kombat:** distinguished requests, approvals and settled trades. Volume is not profit. Tracking needed transaction evidence, verified-history reuse and failure isolation so one account could not block everyone.
- **Domain Kitchen:** linked each payment to one delivery. Retrying must not charge twice or grant twice. Local tests and a working hosted checkout are separate milestones.
- **Model Kombat 2:** kept one specification and clear responsibilities across art, rules and backend work. The inspected player build was development-only; completed assets did not establish a live release.

The method was **docs → SDK/contracts → real data → one tested flow → recovery tests**. Ask AI for evidence and edge-case tests, not just plausible code. [Local evidence and limits](SOURCES.md#lessons-verified-in-our-repository)

[DomaPunks](https://domapunks.com/auction) offers public auction inspiration. [Gochujang](https://gochujang.com) was supplied as pack-opening inspiration but could not be inspected here. [MillionPixelGrid](https://millionpixelgrid.com/) is historical token-use inspiration: its site currently says its launch failed and pixel placement is closed. These are examples to study, not security endorsements.

## Tools and useful links

| Resource | Use it for |
|---|---|
| [Doma docs](https://docs.doma.xyz) · [AI skill](https://github.com/d3-inc/doma-skill) | Concepts, references and examples |
| [Doma MCP](https://mcp.doma.xyz) · [strategy tutorial](https://www.youtube.com/watch?v=pBSNLQKKWqQ) | Supported agent actions and custom strategies |
| [Orderbook SDK](https://www.npmjs.com/package/@doma-protocol/orderbook-sdk) | Domain NFT listings and offers |
| [Doma app](https://app.doma.xyz) | API keys; the supplied route is Account → Developers |
| [Doma explorer](https://explorer.doma.xyz) | Contracts, addresses and transaction evidence |
| [Claude Code](https://claude.com/product/claude-code) · [Codex](https://chatgpt.com/codex) · [Cursor](https://cursor.com) | Building, explaining and testing the app |
| [GitHub](https://github.com) | Code, documentation and collaboration |
| [Cloudflare](https://cloudflare.com) · [Vercel](https://vercel.com) | Hosting and server functions |
| [Supabase](https://supabase.com) | Application records and accounts |
| [AgentRoot](https://blog.agentroot.io/the-agentic-domain-part-1-1-000-domains-doma-xyz-are-now-agent-ready/) | Agent-readable domain discovery |

Choose the services the product actually needs. Keep API keys on the server. Routine collection can run as an ordinary scheduled script; it need not start a model session every time. Verify each service's actual network support and permissions.

## Bring an idea to the community

Share **what people will do, why they return, how tokens are used and who pays you**. Then show one complete journey: an auction someone can finish, a game they want to replay or an address they can use.
