# Research notes: Building on Doma

[Back to the builder guide](README.md)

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
| [Doma's MCP strategy video](https://www.youtube.com/watch?v=pBSNLQKKWqQ) | Its official description presents authorizing an agent, direct trading and creating strategies through MCP. | The description was available; the complete video was not independently replayed. The exact current hosted MCP tool list and authorization flow were not inspected. |
| [AgentRoot discovery article](https://blog.agentroot.io/the-agentic-domain-part-1-1-000-domains-doma-xyz-are-now-agent-ready/) | Describes agent-readable discovery using a well-known JSON document and DNS information. | Useful basis for a readiness checker. Discovery metadata does not itself authorize payments or establish domain ownership. |
| [AgentRoot payments article](https://blog.agentroot.io/the-agentic-domain-part-2-agentic-payments-in-action/) | Describes a Privy-backed wallet with bounded authorization and revocation, separate from local private-key configuration. | Its example transaction links use testnet. Treat production and security statements as publisher claims, not independently executed mainnet tests. |
| [Official registration example](https://github.com/d3-inc/doma-register-example) | Shows registration and renewal, contact verification, API access and payment configuration. | Its defaults are testnet. It is a later integration example, not a prerequisite for a token page or holder-perk app. |

## DEX protocols across chains

These examples show repeated needs around decentralized exchanges. They do not establish that every chain has the same users or that a particular business will work on Doma.

| Primary source | Observed pattern | What transfers, and what does not |
|---|---|---|
| Uniswap V3 deployments: [Ethereum](https://developers.uniswap.org/docs/protocols/v3/deployments/v3-ethereum-deployments), [Base](https://developers.uniswap.org/docs/protocols/v3/deployments/v3-base-deployments) | Factories, quotes, routes and liquidity positions provide building blocks for trading apps. | Pool pages and alerts transfer as product ideas. Addresses, versions and fees require chain-specific verification. V3 is a comparison, not a claim about the newest Uniswap version. |
| PancakeSwap: [V3 contracts](https://developer.pancakeswap.finance/contracts/v3/addresses), [fees and routes](https://docs.pancakeswap.finance/trade/pancakeswap-exchange/fees-and-routes) | BNB Chain trading can combine multiple pool designs and routes. | Discovery, quote displays and history are useful patterns. Do not impose one pool formula or fee on every market. |
| Raydium: [data API](https://docs.raydium.io/api-reference/api-v3/overview), [trade API](https://docs.raydium.io/sdk-api/trade-api) | Solana pool/token data and swap construction support third-party interfaces. | Similar screens need a different integration: Solana programs and token accounts are not EVM contract calls. |
| [Aerodrome protocol documentation](https://aerodrome.finance/docs) | Base markets include different pool designs and protocol-specific liquidity incentives. | Position and fee tools are useful examples. Its voting, locking and reward rights must not be attributed to Doma tokens. |
| [Uniswap interface network support](https://support.uniswap.org/hc/en-us/articles/40074184880525-Networks-on-Uniswap) | Interface support and protocol deployments are separate. | Doma was not on the reviewed interface list. V3-style contracts do not prove the hosted Uniswap app or embed supports Doma. |

## Comparable apps and revenue models

The examples below establish a feature or charging pattern. The Doma versions in the guide are proposals. They are not endorsements, confirmed partnerships or promises of income.

| Example and source | Evidence used | Doma adaptation and limit |
|---|---|---|
| [DEX Screener API](https://docs.dexscreener.com/api/reference), [paid visibility](https://docs.dexscreener.com/boosting), [API terms](https://docs.dexscreener.com/api/api-terms-and-conditions) | Market information, token profiles and paid promotion demonstrate data and visibility products. | Alerts and directories can have paid features. Check data coverage and commercial-use terms; a paid profile is not a safety certification. |
| [Zerion Premium](https://help.zerion.io/en/articles/9760851-zerion-premium) and [chain coverage](https://zerion.io/api/chains) | Paid portfolio features and exports demonstrate an annual-access product, purchased with one payment rather than automatic renewal. | Start with balances. Complete profit-and-loss reporting needs cost basis and fees. API coverage varies; Doma support was not established. |
| [Guild](https://guild.xyz/) and [plans](https://guild.xyz/pricing) | Holder access, roles, quests and campaign tools coexist with paid community-management plans. | Communities may pay for setup and ongoing management. Doma compatibility was not verified; an app may need its own balance-checking integration. |
| [0x monetization](https://docs.0x.org/evm/0x-swap-api/guides/monetize-your-app-using-swap) and [chains](https://docs.0x.org/docs/introduction/supported-chains) | Documents integrator fees for supported swap integrations. | Fees require an actual supported route and execution. Doma was absent from the reviewed chain list. Building a swap interface does not automatically earn liquidity-provider fees. |
| [Jupiter Swap API](https://developers.jup.ag/docs/swap) | Solana routing, transaction construction and integrator-fee options. | A useful advanced comparison. This is Solana infrastructure, not a Doma widget. Current Swap documentation supersedes older Ultra tutorials. |
| [MoonPay Commerce FAQ](https://support.moonpay.com/en/articles/466267-moonpay-commerce-faqs) | Checkout and payment links illustrate selling real goods or services using supported crypto assets. | Processor fees are not automatically merchant revenue. Check the actual chain/token list; Doma payment support was not verified. |
| [Superteam Earn FAQ](https://docs.superteam.fun/the-superteam-handbook/community/faqs/superteam-earn-faq) | Distinguishes competitive bounties from hiring a selected freelancer for a project. | A Doma board can coordinate sponsor-funded work. Listing or management fees are our proposal; this source does not establish a Superteam commission. |
| [DEGEN tipping announcement](https://blog.degen.tips/introducing-the-degen-mini-app) | Illustrates a community asset used for voluntary creator tips. | A product pattern from an announcement, not a fresh test of the mini-app. Tips pay creators; any separate platform fee needs explicit terms. |
| [Axie Origins Shop](https://blog.axieinfinity.com/p/origins-shop-is-live) and [current app overview](https://support.axieinfinity.com/hc/en-us/articles/23526115430299-App-Axie-Overview) | Cosmetic/digital-good sales provide a game monetization example. | Doma cosmetics can use ordinary account records. NFTs, resale and promises of player earnings are not required. |

## Supplied links and inspiration

- [Doma developer docs](https://docs.doma.xyz), [MCP](https://mcp.doma.xyz) and [Doma app](https://app.doma.xyz) remain official starting points. The supplied API-key instructions are Account > Developers; this logged-in screen was not inspected. Direct documentation/MCP fetches were unavailable through the research tools, so their availability and full current behavior are not certified here.
- [MillionPixelGrid](https://millionpixelgrid.com/) currently states that its launch did not succeed and pixel placement is closed. Treat staking tokens to place pixels as historical inspiration, not an active product recommendation. Withdrawal was not tested.
- [Gochujang](https://gochujang.com/) was supplied as a pack-opening example. Its page could not be fetched in this review. No fresh claim about prices, backing, payout behavior or live checkout is made.
- [DomaPunks auction](https://domapunks.com/auction) publicly describes daily NFT auctions, refunds to outbid participants and payments to a vault. Reading that page does not verify vault balances, redemption rules or contract execution.

The guide retains the supplied tools: [Claude Code](https://claude.com/product/claude-code), [Codex](https://chatgpt.com/codex), [Cursor](https://cursor.com), [GitHub](https://github.com), [Cloudflare](https://cloudflare.com), [Vercel](https://vercel.com) and [Supabase](https://supabase.com). They are alternatives for coding, source control, hosting and storage. No current pricing, free-tier allowance, performance or universal compatibility is promised. A project does not need accounts with every provider.

## Lessons verified in our repository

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

For updates, record the review date, exact source, what changed and what remains unknown. Describe proposed demand, prices and revenue as hypotheses until real users validate them.
