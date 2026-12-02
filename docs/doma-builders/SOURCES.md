# Research notes: Building on Doma

[Back to the builder guide](README.md) · [Step-by-step build path](BUILD_PATH.md)

**Reviewed: 2 December 2026.** This appendix records the evidence behind the guide, including its limits. It is a reference for updating the resource, not a claim that every integration has been tested in production.

## How to read the evidence

- **Documented:** the provider describes the capability in its own documentation or code.
- **Observed:** the public page or local implementation was inspected during this research.
- **Proposed:** our adaptation or business model. It has not demonstrated customer demand or revenue on Doma.
- **Unverified:** an exact endpoint, integration, deployment or current behavior still needs confirmation.

Research used public documentation, package documentation and read-only inspection of this repository. It did not install a skill, access private databases, connect a wallet, execute a contract, make a purchase or test payouts. An accessible website is not a security audit. Sources can change after this review date.

## Doma capabilities and tools

| Source | What it supports | Boundary for builders |
|---|---|---|
| [Doma chain reference](https://github.com/d3-inc/doma-skill/blob/main/references/chains.md) | Mainnet chain ID 97477, testnet 97476, ETH gas, and separate deployments. | A domain token is not the chain's gas currency. Confirm the network and deployment for each integration. |
| [Doma token swaps](https://github.com/d3-inc/doma-skill/blob/main/references/token-swaps.md) | Fractional tokens use a launchpad before graduation and Uniswap V3 pools afterwards. | Market status determines the venue. Do not assume every token has an open-market pool or a usable swap route. |
| [Doma GraphQL reference](https://github.com/d3-inc/doma-skill/blob/main/references/graphql-api.md) | Documents token, pool, currency, DNS and subdomain queries; `Api-Key` authentication; `/v1/graphql`. | The repository uses another path, discussed below. Published fields and examples still need a read-only check against the intended environment. |
| [Doma skill repository](https://github.com/d3-inc/doma-skill) and [instructions](https://github.com/d3-inc/doma-skill/blob/main/SKILL.md) | The skill supplies instructions around a CLI with reads and state-changing actions. | Installing instructions does not make every action read-only. The local CLI wallet setup differs from delegated wallet authorization. Do not paste private keys into an AI conversation. |
| [Doma subdomains](https://github.com/d3-inc/doma-skill/blob/main/references/subdomains.md) | After the parent owner enables minting, holders can stake parent fractions for a subdomain NFT and configure its DNS. Unstaking releases it. | Check availability and required stake. Holding fractions alone does not grant the parent domain's DNS control. Staked tokens are not the app builder's sales revenue. |
| [Nameserver permissions](https://github.com/d3-inc/doma-skill/blob/main/references/nameservers.md) and [DNS operations](https://github.com/d3-inc/doma-skill/blob/main/references/dns-management.md) | Registry-level changes require the appropriate ownership and capability; DNS supports conventional record types. | A profile builder must check authorization and hosting requirements. Ownership of one subdomain does not confer root-domain authority. |
| [Orderbook SDK package](https://www.npmjs.com/package/@doma-protocol/orderbook-sdk) and [published 0.1.8 README](https://unpkg.com/@doma-protocol/orderbook-sdk@0.1.8/README.md) | The package describes creating, buying and cancelling NFT listings, plus NFT offers using contract/token identifiers. | This is the whole-domain NFT marketplace surface, not a general fractional-token swap SDK. The README was read through a direct HTTPS request after crawler access failed. No package was installed. |
| [Doma Orderbook API](https://docs.doma.xyz/api-reference/orderbook-api) | Documents fixed-price listings, offers, fulfillment, supported payment currencies and required marketplace fees. | A listing's start/end times do not establish highest-bid auction settlement. Arbitrary domain tokens are not automatically accepted payment currencies; a builder's fee needs an explicit supported mechanism. |
| [Doma fractionalization API](https://docs.doma.xyz/api-reference/doma-fractionalization) | Documents whole-domain buyouts priced at the maximum of the original minimum, current fully diluted value and its time-weighted value; settlement and subsequent fractional redemption use USDC.e. | Buying fractions is different from buying the domain. After buyout, the old fractions represent a redemption claim rather than continuing domain ownership. Pooling funds and group custody require additional application logic. |
| [Programmable DNS](https://docs.doma.xyz/programmable-dns) and [Proxy Doma Record API](https://docs.doma.xyz/api-reference/doma-smart-contracts-api/evm-proxy-doma-record-api) | Describe synthetic rights and capability-checked DNS management. The conceptual documentation explicitly includes leasing as a use case. | This does not establish a ready-made rental contract. Verify deployment support for the required delegation, then implement and test rent collection, expiry, reclaiming rights and renewal responsibility. |
| [Name Token Contract API](https://docs.doma.xyz/api-reference/doma-smart-contracts-api/evm-name-token-contract-api) | Exposes domain expiration, transfer locks and capability checks. | Domain registration expiry is not a renter's lease expiry. A marketplace must check whether the underlying NFT can actually transfer or grant the promised capability. |
| [Doma's MCP strategy video](https://www.youtube.com/watch?v=pBSNLQKKWqQ) | Its official description presents authorizing an agent, direct trading and creating strategies through MCP. | The description was available; the complete video was not independently replayed. The exact current hosted MCP tool list and authorization flow were not inspected. |
| [AgentRoot discovery article](https://blog.agentroot.io/the-agentic-domain-part-1-1-000-domains-doma-xyz-are-now-agent-ready/) | Describes agent-readable discovery using a well-known JSON document and DNS information. | A foundation for agents finding services and marketplaces. Discovery metadata does not itself authorize payments or establish domain ownership. |
| [AgentRoot payments article](https://blog.agentroot.io/the-agentic-domain-part-2-agentic-payments-in-action/) | Describes a Privy-backed wallet with bounded authorization and revocation, separate from local private-key configuration. | Its example transaction links use testnet. Treat production and security statements as publisher claims, not independently executed mainnet tests. |
| [Official registration example](https://github.com/d3-inc/doma-register-example) | Shows registration and renewal, contact verification, API access and payment configuration. | Its defaults are testnet. A registration storefront also needs actual registrar/payment arrangements and clear ownership and renewal terms. |

## Domain marketplace products: foundation versus new work

These are substantial application proposals, not claims that a documented primitive supplies the whole business. Builders still need a clear customer, a working transaction flow and a reason to return.

| Product | What users bring and receive | Proposed builder revenue | Native foundation and custom work |
|---|---|---|---|
| **Domain auction house** | Owners list whole-domain NFTs; buyers browse, make offers or purchase. Optional timed auctions add bidding and a closing deadline. | Listing services, featured placement or an explicitly supported transaction fee. | [Orderbook listings and offers](https://docs.doma.xyz/api-reference/orderbook-api) are documented. Highest-bid selection, escrow/refunds and deadline settlement need separate implementation. Fractional tokens do not give a holder the underlying NFT to auction. |
| **Subdomain storefront** | Holders stake a parent's fractional tokens for a usable address, then connect a site, shop or profile. | Site setup, hosting, templates and managed DNS. | [Stake-to-use subdomains](https://github.com/d3-inc/doma-skill/blob/main/references/subdomains.md) require parent-owner enablement. The stake is not a service payment. Hosting and the storefront experience are the builder's product. |
| **Domain rental market** | Owners offer temporary website/DNS use; customers pay rent, potentially in supported domain tokens. | A disclosed rental-service fee or managed-site subscription. | [Domain capabilities](https://docs.doma.xyz/programmable-dns) provide a foundation. Deployable delegation, lease expiry, recovery of rights and payment enforcement still need verification and custom work. A subscription page alone does not enforce a lease. |
| **Domain buyout club** | People fund acquisition of a named domain, then use it under agreed group rules. Refunds apply if acquisition fails. | A disclosed success or management fee. | [Native buyout and fractional redemption](https://docs.doma.xyz/api-reference/doma-fractionalization) are documented. Pooled contributions, refund rules and post-purchase custody/governance are custom. Funding in other tokens requires explicit conversion into the settlement currency. |

The public [DomaPunks auction](https://domapunks.com/auction) is useful local ecosystem inspiration for an auction experience. It is not evidence that Doma's domain Orderbook API already implements auction escrow or that its contract design can be reused unchanged.

## DEX protocols across chains

These examples show repeated needs around decentralized exchanges. They do not establish that every chain has the same users or that a particular business will work on Doma.

| Primary source | Observed pattern | What transfers, and what does not |
|---|---|---|
| Uniswap V3 deployments: [Ethereum](https://developers.uniswap.org/docs/protocols/v3/deployments/v3-ethereum-deployments), [Base](https://developers.uniswap.org/docs/protocols/v3/deployments/v3-base-deployments) | Factories, quotes, routes and liquidity positions provide building blocks for trading apps. | Trading terminals and liquidity-management products can use these patterns. Addresses, versions and fees require chain-specific verification. V3 is a comparison, not a claim about the newest Uniswap version. |
| PancakeSwap: [V3 contracts](https://developer.pancakeswap.finance/contracts/v3/addresses), [fees and routes](https://docs.pancakeswap.finance/trade/pancakeswap-exchange/fees-and-routes) | BNB Chain trading can combine multiple pool designs and routes. | Discovery, quote displays and history are useful patterns. Do not impose one pool formula or fee on every market. |
| Raydium: [data API](https://docs.raydium.io/api-reference/api-v3/overview), [trade API](https://docs.raydium.io/sdk-api/trade-api) | Solana pool/token data and swap construction support third-party interfaces. | Similar screens need a different integration: Solana programs and token accounts are not EVM contract calls. |
| [Aerodrome protocol documentation](https://aerodrome.finance/docs) | Base markets include different pool designs and protocol-specific liquidity incentives. | Position and fee tools are useful examples. Its voting, locking and reward rights must not be attributed to Doma tokens. |
| [Uniswap interface network support](https://support.uniswap.org/hc/en-us/articles/40074184880525-Networks-on-Uniswap) | Interface support and protocol deployments are separate. | Doma was not on the reviewed interface list. V3-style contracts do not prove the hosted Uniswap app or embed supports Doma. |

## Comparable products and business models

These examples establish product mechanics. The proposed Doma revenue models are our adaptations, not verified earnings or partnerships.

| Primary source | What the example establishes | What must be built or checked for Doma |
|---|---|---|
| [Polymarket resolution](https://docs.polymarket.com/concepts/resolution), [positions](https://docs.polymarket.com/trading/positions/how-positions-work), [contracts](https://docs.polymarket.com/resources/contracts), [fees](https://docs.polymarket.com/trading/fees) | Outcome positions, predefined result rules, resolution infrastructure and market-dependent fees. Reviewed contract documentation identifies Polygon, not Doma. | Separate a two-sided prediction pool from a tradable market. Both need funding, result authority, disputes and cancellation. UMA/Chainlink support on Doma was not established. Fees are not all profit; rebates and costs matter. |
| [NFTfi introduction](https://docs.nftfi.com/overview/introduction), [repayment](https://docs.nftfi.com/borrow/repaying-a-loan), [collateral listing](https://docs.nftfi.com/borrow/listing-collateral) | Fixed-term peer-to-peer NFT loans; repayment releases collateral and default can permit foreclosure. Supported collateral is restricted. | No Doma integration or domain collateral support is established. Verify ownership transfer, escrow, renewal obligations, lender selection and default behavior. Fractional-token lending is a separate design. |
| [UniswapX overview](https://developers.uniswap.org/docs/liquidity/uniswapx/overview) | Signed swap orders and competition among fillers, potentially using public and private liquidity. | A Doma peer-to-peer desk needs supported settlement and actual counterparties. It cannot promise a better price or no future market impact. Custom escrow and direct exchange are not interchangeable with a copied interface. |
| [Gods Unchained Conquest](https://portal.godsunchained.com/blog/new-game-mode-conquest) | An official announcement describes a token-paid competitive mode and token/card/cosmetic rewards. | Use as a game-economy example, not a portable integration or proof of operator margin. Verify game outcomes server-side; keep reserved prizes separate from fees. |
| [Charged Particles v2](https://medium.com/charged-particles/charged-particles-v2-is-live-3d1cc2c7c7ad), [fee utility announcement](https://medium.com/charged-particles/charged-particles-announces-new-utility-for-ionx-token-e9cff4cea7af) | Historical official descriptions of NFTs containing other assets, withdrawals, optional timelocks and minting/nesting fees. | No Doma deployment or current service availability was certified. A Doma adaptation needs escrow, ownership-linked redemption and exact reserves. Collectible resale premiums are not additional backing. |
| [Party protocol](https://docs.partydao.org/) | Crowdfunds, governance and distributions provide a group-ownership product pattern. | Does not establish a Doma deployment. A domain buyout club must define custody, contributions, purchase failure and group decisions. Native Doma fractional redemption is distinct from a group's contribution receipts. |
| [Juicebox project guide](https://docs.juicebox.money/user/) | Project funding with treasury rules, supporter assets and configurable cash-out behavior. | A Doma crowdfunding adaptation must specify its own supported asset, spending authority, milestones and refunds. A refund is not guaranteed just because a campaign is called crowdfunding. |
| [Axie shop](https://blog.axieinfinity.com/p/origins-shop-is-live) | Game content and cosmetics provide a sales model beyond prize campaigns. | A Doma game can sell useful content without inventing investment returns or requiring every item to be an NFT. |
| [0x integrator fees](https://docs.0x.org/evm/0x-swap-api/guides/monetize-your-app-using-swap), [supported chains](https://docs.0x.org/docs/introduction/supported-chains), [Jupiter Swap](https://developers.jup.ag/docs/swap) | Supported integrations can include application fees; Jupiter's API is Solana-specific. | Doma was not in the reviewed 0x support list. Do not promise a usable widget, route or fee stream merely because Doma has DEX pools. |

Domain rentals, prediction markets, lending and redeemable collectibles remain proposed applications. AI can help implement them, but prototype correctness, contract security and the legal requirements of an actual launch are separate questions.

## Supplied links and inspiration

- [Doma developer docs](https://docs.doma.xyz), [MCP](https://mcp.doma.xyz) and [Doma app](https://app.doma.xyz) remain official starting points. The supplied API-key instructions are Account > Developers; this logged-in screen was not inspected. The web crawler could not fetch several documentation pages; their published `.md` versions were successfully read over HTTPS. The authenticated MCP runtime was not inspected.
- [MillionPixelGrid](https://millionpixelgrid.com/) currently states that its launch did not succeed and pixel placement is closed. Treat staking tokens to place pixels as historical inspiration, not an active product recommendation. Withdrawal was not tested.
- [Gochujang](https://gochujang.com/) was supplied as a pack-opening example. Its page could not be fetched in this review. No fresh claim about prices, backing, payout behavior or live checkout is made.
- [DomaPunks auction](https://domapunks.com/auction) publicly describes daily NFT auctions, refunds to outbid participants and payments to a vault. Reading that page does not verify vault balances, redemption rules or contract execution.

The guide retains the supplied tools: [Claude Code](https://claude.com/product/claude-code), [Codex](https://chatgpt.com/codex), [Cursor](https://cursor.com), [GitHub](https://github.com), [Cloudflare](https://cloudflare.com), [Vercel](https://vercel.com) and [Supabase](https://supabase.com). They are alternatives for coding, source control, hosting and storage. No current pricing, free-tier allowance, performance or universal compatibility is promised. A project does not need accounts with every provider.

## Lessons verified in our repository

The companion [build path](BUILD_PATH.md) is a proposed learning and delivery sequence derived from these lessons. Its Next.js starter commands and flags were checked against the official [installation guide](https://nextjs.org/docs/app/getting-started/installation) and [create-next-app reference](https://nextjs.org/docs/app/api-reference/cli/create-next-app). No starter was installed or application built as part of writing this workbook. Suggested filenames are application design choices, not Doma APIs. Auction contracts, test deployments and payment flows remain work for the reader to implement and verify.

These locally inspected files support implementation lessons, not a current production audit. Some are unpublished, so paths are review references rather than public download links. The three guide files can be shared without publishing application code. Participant identities, wallet mappings and private operating details are omitted.

| Local evidence | Lesson used in the guide |
|---|---|
| Launch Wars adapter: `src/lib/s7/launchpad.ts` | Addresses and interfaces were obtained from an official CLI and cross-checked. Launchpad and graduated markets are handled separately. Its historical package version is not a recommendation to install an obsolete release. |
| Registry verifier: `scripts/bots/verify-token-zone-registry.cjs` | Discovery is followed by checks of chain, contract metadata and pool identity. A matching ticker is insufficient. |
| Trade source: `scripts/bots/lib/public-trade-source.cjs` | Actual trade evidence is separate from requests, approvals and wallet discovery. A successful transaction need not be a completed economic trade. |
| Shop delivery: `docs/domain-kitchen-shop-delivery.md` | Payment confirmation binds the payer, agreed terms and transfer event; retries must not grant twice or silently request another payment. This document labels the shop a configurable foundation, not an activated public checkout. |
| Kitchen handoff: `docs/domain-kitchen-finish-execution.md` | The November 28 record distinguishes local/synthetic tests from hosted wallet/payment verification and owner-controlled release. |
| MK2: `src/app/mk2/page.tsx`, `docs/mk2/CODEX_HANDOFF.md` | The inspected player entry is development-only. Local game features and approved concepts do not establish a live launch. |
| History cache: `scripts/bots/lib/verified-history.cjs` | Reuse checked history while handling incomplete reads and corrections. Ordinary scheduled collection need not start a model session for every refresh. |
| Arcade copy: `src/lib/arcade/strings.ts` | The current source says no season is live. Historical season code is inspiration, not evidence of a current reward campaign. |

## Unresolved details and update rules

1. **GraphQL path:** the official skill reference documents `https://api.doma.xyz/v1/graphql`; inspected repository adapters use `https://api.doma.xyz/graphql`. No authenticated call was made to settle current compatibility. Confirm the intended endpoint with a small read before implementation; keep it configurable.
2. **Price units:** similarly named price fields must not be assumed identical. Verify the exact schema and a known example; do not invent a scaling divisor. Pool price and total liquidity are not an executable quote for a particular sale.
3. **Provider support:** outside apps demonstrate ideas. Absence from a reviewed support list means no supported integration was established here, not that one can never be added.
4. **MCP and wallet setup:** confirm current tools, permissions and network in the official flow. Local CLI configuration and delegated agent wallets are separate paths. This guide does not reproduce secret-handling commands or authorize automatic trading.
5. **Tutorial status:** keep code samples, testnet demos, local builds and tested mainnet behavior explicitly separate. Recheck links and product status before sharing a refreshed edition.
6. **Auctions and rentals:** listings/offers and DNS capabilities are documented foundations. Do not label timed bidding, refundable auction custody, temporary delegation or automatic rental recovery as existing integrations until their exact contracts and behavior are verified.
7. **Group acquisitions:** native buyout does not supply a group treasury or voting system. Confirm the current buyout quote, supported launch state, custody, registrar claim obligations and contributor exit rules before collecting funds. Fractional-token balances alone do not appoint an owner or authorize DNS changes.

For updates, record the review date, exact source, what changed and what remains unknown. Describe proposed demand, prices and revenue as hypotheses until real users validate them.
