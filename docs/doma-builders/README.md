# Build something useful on Doma

**A community guide to building with AI, earning from useful products, and giving domain tokens something to do.**

Research reviewed December 2, 2026. [Sources and verification notes](SOURCES.md) · [Discord introduction](DISCORD_POST.md)

Jump to [the ideas](#3-ten-ideas-you-can-build), [your first build](#6-your-first-build-step-by-step), or [useful links](#7-useful-links-with-a-purpose).

Start with a problem you recognize: finding a token's real address, checking several wallets, giving holders a useful perk, or selling something your community wants.

AI can help you write the app, explain unfamiliar code and test it. You still choose what the product does, check the evidence and decide when it is ready for other people.

## Start here: three good first projects

| Your starting point | Build this | Your first milestone | Who might pay later? |
|---|---|---|---|
| You like design, writing or research | A useful page for one domain token | Correct token details, links and a clear explanation of its uses | A community paying for setup and maintenance |
| You keep checking the same prices | A watchlist and alert bot | One reliable alert for one verified market | Users or communities wanting more alerts and history |
| You run a community or make useful content | A holder-perks page | One real benefit unlocked by a verified holding | A community paying you to build and manage its membership |

The token page is the easiest starting point. Alerts add background jobs. Private membership adds wallet sign-in and server-side access checks. You can build each in small steps; none needs a new token or a new exchange contract.

Ask three potential users what they currently do instead. Start with one useful feature.

## 1. What Doma gives a builder

Doma connects internet domains with blockchain applications. Keep two assets separate: a whole-domain ownership NFT and fungible fractions. An NFT identifies a distinct asset; fungible tokens are interchangeable units. Buying fractions does not automatically give you control of the whole domain or its DNS. [Ownership permissions](https://github.com/d3-inc/doma-skill/blob/main/references/nameservers.md)

Doma mainnet uses chain ID **97477**, testnet uses **97476**, and native transaction fees use **ETH**. Its documented contracts work with familiar Ethereum-style tooling. Always select the correct network and verify a token by contract address, not just its name. [Official network reference](https://github.com/d3-inc/doma-skill/blob/main/references/chains.md)

Domain-token trading has stages. Doma documents launchpad trading before graduation and Uniswap V3 pools after successful graduation. An app should check the asset's current status instead of assuming every token has an open-market pool. [Official swap reference](https://github.com/d3-inc/doma-skill/blob/main/references/token-swaps.md)

For data, Doma's published GraphQL reference describes token metadata, status, pools, prices, volume and DNS information. GraphQL is simply an API where your app requests the fields it needs. Blockchain RPC provides another route to balances and transaction records. [Official API reference](https://github.com/d3-inc/doma-skill/blob/main/references/graphql-api.md)

There is also a domain-specific use: where the parent owner enables it, people can stake the parent's fractional tokens to claim a subdomain and manage that subdomain's DNS. The required stake depends on the label; releasing the stake releases the subdomain. This does not grant control of the parent domain. [Official subdomain reference](https://github.com/d3-inc/doma-skill/blob/main/references/subdomains.md)

Your app can add its own benefits on top: access, discounts, digital goods, community services or game cosmetics. Those benefits exist because the app delivers them, not because every domain token automatically includes them.

## 2. What other DEX ecosystems teach us

A DEX is an exchange that uses blockchain transactions. Builders around exchanges make discovery, price, wallet, membership and payment tools. These patterns appear across several ecosystems, with different adoption on each.

| Example | What builders can learn | What must be adapted for Doma |
|---|---|---|
| [Uniswap on Ethereum and Base](https://developers.uniswap.org/docs/protocols/v3/deployments/v3-base-deployments) | Pool pages, quotes, activity and liquidity-position tools | Network, deployments, token addresses and data sources |
| [PancakeSwap on BNB Chain](https://docs.pancakeswap.finance/trade/pancakeswap-exchange/fees-and-routes) | Discovery and trading interfaces across several pool types | Routing, pool design and fee calculations |
| [Raydium on Solana](https://docs.raydium.io/api-reference/api-v3/overview) | Token discovery, prices and pool analytics | Solana uses different programs and transaction tooling |
| [Aerodrome on Base](https://aerodrome.finance/docs) | Liquidity dashboards and fee/reward reporting | Its incentives and token rights are specific to that protocol |

Borrow the useful product idea, then build the Doma connection correctly. A chart does not create liquidity. A swap moves assets; providing liquidity puts assets into a trading pool. A builder's service fee is different from a liquidity provider's fee.

Do not paste an outside swap widget into an app and assume it works on Doma. For example, Jupiter's Swap API is for Solana, and 0x's published supported-chain list does not currently list Doma. [Jupiter Swap API](https://developers.jup.ag/docs/swap), [0x supported chains](https://docs.0x.org/docs/introduction/supported-chains)

## 3. Ten ideas you can build

These are proposed Doma products. Outside examples show product patterns; customers, revenue and Doma integrations still need validation.

### 1. A token homepage people can trust

**Who it helps:** newcomers trying to find a domain token's correct address, links, market and actual uses.

**Smallest useful version:** one mobile-friendly page with verified network and contract, project description, official links, market status, holder benefits and a data timestamp. Start with one community, then offer a directory.

**How you could earn:** charge the community for setup, updates or custom design. Later, offer clearly labelled sponsored placements. Payment must not buy a fake safety rating.

**Token job:** explain and link to real benefits. Reading the page need not require holding anything.

**Tools and difficulty:** a basic website, Doma data and GitHub. Beginner; no wallet transaction needed. DEX Screener's token information pages are useful inspiration for the information people look for. [Example](https://docs.dexscreener.com/token-listing)

**Ask your AI:**

> Build a mobile-friendly information page for one Doma domain token. Start with clearly labelled sample data. Identify the exact chain and contract from official sources. Show market status, official links and when data was checked. Keep API keys on the server. Do not add trading or connect a wallet yet.

### 2. A watchlist and price or liquidity alert bot

**Who it helps:** holders who repeatedly check the same markets and community managers answering price questions.

**Smallest useful version:** watch one verified pool and notify a subscriber when a chosen threshold is crossed. Include the market, timestamp and link. Add cooldowns so one movement does not create repeated messages.

**How you could earn:** offer paid saved watches, extra delivery channels or reports. A community could pay a monthly hosting and support fee.

**Token job:** tokens are monitored; users do not need to buy or deposit them to receive information.

**Tools and difficulty:** Doma data, a small scheduled worker, a database and a Discord bot. Beginner to intermediate. DEX Screener documents similar market fields, but using its commercial data requires respecting its API terms. [API](https://docs.dexscreener.com/api/reference), [terms](https://docs.dexscreener.com/api/api-terms-and-conditions)

**Ask your AI:**

> Build a read-only Doma watchlist with one test alert. Store the exact pool and token addresses. Show stale data as stale, not zero. Add a cooldown and a dry-run log before sending messages. Use a normal scheduled script for checks; an AI session should not be required every time.

### 3. A simple wallet dashboard

**Who it helps:** people holding several domain tokens or checking more than one public address.

**Smallest useful version:** paste an address and see supported balances, verified contract links, recent recorded transfers and data freshness. Public-address reads do not require a signing key. [Official read-only balance example](https://github.com/d3-inc/doma-skill/blob/main/scripts/doma-balance.sh)

**How you could earn:** sell saved-wallet features, exports or recurring reports. Zerion provides an example of charging for additional portfolio tools. [Zerion Premium](https://help.zerion.io/en/articles/9760851-zerion-premium)

**Token job:** make existing holdings easier to understand. A price estimate is not a promise that the whole balance can be sold at that price.

**Tools and difficulty:** public RPC reads, Doma metadata and a website. Beginner for balances; accurate profit and loss is advanced. Transfers, fees and missing purchase history make profit calculations much harder.

**Ask your AI:**

> Build a read-only holdings page for a public Doma address. Use exact integer-safe token amounts and verified decimals. Show unavailable data explicitly. Do not call transfers purchases or display profit without reliable cost history. No private keys, spending approvals or transactions are needed.

### 4. A holder-perks page

**Who it helps:** communities, educators and creators who can offer something useful to holders.

**Smallest useful version:** one genuine benefit, such as a template library, workshop recording, office hour or download, unlocked by holding a specified token amount.

**How you could earn:** the community pays you to build and maintain the service. A creator can also sell separate services. Merely checking a balance does not create revenue for you.

**Token job:** holding qualifies someone for access. Tokens stay in their wallet. Clearly explain when access ends after a sale or transfer.

**Tools and difficulty:** wallet sign-in, a server-side balance check and protected content. Intermediate. Guild demonstrates the membership pattern; this guide does not establish Guild support for Doma. [Guild](https://guild.xyz/)

**Ask your AI:**

> Build one protected download unlocked by a verified Doma token holding. Use a nonce-based sign-in message and server-side authorization for the exact chain and token. Recheck when access is requested. Test wallet changes and transferred-away balances. Do not request token approval or payment to verify membership.

### 5. A small digital shop

**Who it helps:** creators selling art, templates, guides, software or event access that customers actually want.

**Smallest useful version:** one product, one supported payment asset, a clear quote and reliable delivery. Add more assets only after the first payment journey works.

**How you could earn:** the product sale, less delivery, support and processing costs. A checkout provider's fee is not automatically your revenue. MoonPay Commerce illustrates the checkout pattern, not verified Doma support. [Official FAQ](https://support.moonpay.com/en/articles/466267-moonpay-commerce-faqs)

**Token job:** pay for a product, or qualify for a discount. State who receives the tokens. If using a cash-denominated price, explain how the token quote is set and when it expires.

**Tools and difficulty:** website, product storage and a verified payment flow. Intermediate; implement delivery and receipt recovery before accepting real payments.

**Ask your AI:**

> Prototype a one-product shop with simulated Doma payments. Show the asset, amount, recipient and quote expiry. Deliver the product only after server verification. Handle rejected payments, duplicate receipts and a refresh after broadcast without asking the customer to pay twice. Keep real payments disabled during the prototype.

### 6. A small game or avatar builder

**Who it helps:** a community that wants something fun to make, customize and share.

**Smallest useful version:** a free avatar editor or one short browser game. Add an optional community frame, outfit or room theme after the basic experience is enjoyable.

**How you could earn:** sell cosmetic items, commissions or sponsored themes. Build the entertainment value first; expected token appreciation is not a product feature.

**Token job:** holding unlocks a theme, or spending buys a clearly described cosmetic. These are different choices. An item can be an ordinary account record; it does not have to become an NFT.

**Tools and difficulty:** a web game framework or ordinary web UI, art assets and account storage. Intermediate. Axie's cosmetic shop is a comparable product pattern, with its own economy and chain. [Origins shop](https://blog.axieinfinity.com/p/origins-shop-is-live)

**Ask your AI:**

> Make a free browser avatar editor with three cosmetic slots and a shareable image. Use sample community artwork. Design one optional tokenholder theme without promising earnings or changing gameplay strength. Build the editor first; keep wallet checks and purchases as separate later steps.

### 7. A quest and bounty board

**Who it helps:** projects needing translations, testing, art, tutorials or small tools, and members looking for useful work.

**Smallest useful version:** list tasks with a sponsor, clear deliverable, deadline, review process and reward. State whether every accepted submission is paid or only selected winners are paid.

**How you could earn:** charge sponsors for campaign setup, review coordination and reporting. Contributors earn the task rewards. Those are separate revenue streams.

**Token job:** sponsors can fund work using an agreed domain token. Token quantity and payment terms should be explicit, rather than promising a fixed future value.

**Tools and difficulty:** website, submission form and database. Beginner if sponsors review and pay directly; escrow is a separate advanced project. Superteam Earn provides a useful jobs-and-bounties comparison. [Official FAQ](https://docs.superteam.fun/the-superteam-handbook/community/faqs/superteam-earn-faq)

**Ask your AI:**

> Build a Doma community task board with sample listings and submissions. Every task needs scope, sponsor, deadline, selection method and payment terms. Start with direct sponsor payouts recorded manually. Do not invent funded rewards, custody funds or add an escrow contract.

### 8. A creator page with tipping

**Who it helps:** tutorial writers, artists and community helpers who want supporters to find and reward their work.

**Smallest useful version:** a profile, links to work, a verified recipient address and an optional tip button for one asset.

**How you could earn:** creators receive voluntary tips. A builder could charge for customized pages or a disclosed service. If taking a payment fee, show it before the user confirms.

**Token job:** a voluntary payment for a contribution someone values. It should not require a recurring spending allowance.

**Tools and difficulty:** website and, later, a wallet-confirmed payment. Intermediate once payments are enabled. Degen's tipping announcement illustrates the social-payment idea; it is not a Doma integration or a promise about its current app. [Example](https://blog.degen.tips/introducing-the-degen-mini-app)

**Ask your AI:**

> Create a mobile creator profile with work samples and a simulated token tip. Show the recipient, network, token and full amount before confirmation. Make tipping optional. Do not request unlimited allowances or silently convert another asset.

### 9. A subdomain profile or website builder

**Who it helps:** members who want a personal page or useful address under a participating domain.

**Smallest useful version:** check whether subdomain minting is enabled, show name availability and required stake, then preview a profile. Separate those reads from claiming and DNS changes.

**How you could earn:** charge for page setup, hosting, themes or support. The tokens a user stakes in Doma's protocol are not your sales revenue.

**Token job:** eligible parent-domain tokens secure use of the subdomain under the protocol's rules. Explain what happens to access when the stake is withdrawn.

**Tools and difficulty:** Doma subdomain data, existing claim functionality and a hosting provider. Intermediate; use the protocol's documented flow instead of inventing a new lock contract. [Subdomain workflow](https://github.com/d3-inc/doma-skill/blob/main/references/subdomains.md)

**Ask your AI:**

> Prototype a subdomain profile builder. First check enabled status, label availability and required stake using current official Doma documentation. Preview the site without a transaction. Explain the claim, DNS and unstake steps separately. Never assume a fraction holder controls the parent's DNS.

### 10. A domain and agent-readiness checker

**Who it helps:** domain owners and small businesses wanting their websites to be understandable to AI tools.

**Smallest useful version:** check public DNS and website metadata, explain missing information and produce a plain-language report. AgentRoot's discovery format provides one specific protocol to inspect, not a universal certification. [AgentRoot introduction](https://blog.agentroot.io/the-agentic-domain-part-1-1-000-domains-doma-xyz-are-now-agent-ready/)

**How you could earn:** setup services, fixing clearly identified problems and ongoing monitoring. Do not sell an unsupported promise of traffic, rankings or AI purchases.

**Token job:** optional benefits for holders; tokens are not necessary for the basic checker. Root DNS changes require the appropriate ownership and permissions. [Doma nameserver permissions](https://github.com/d3-inc/doma-skill/blob/main/references/nameservers.md)

**Tools and difficulty:** website checks, DNS lookups and a report page. Beginner for read-only checks; authorized setup is a later service.

**Ask your AI:**

> Build a read-only domain readiness report. Check public DNS and the documented AgentRoot discovery files. Explain pass, missing and unknown separately. Link every recommendation to its specification. Do not change DNS, create payment permissions or present the report as a guarantee of AI traffic.

## 4. Give tokens a clear job

Start with this sentence: **"A user brings this token because it lets them _____."** If the answer is only "hope the price rises," the app has not added a usable benefit.

| Method | What the user does | What the app must deliver |
|---|---|---|
| Hold | Keeps tokens in their wallet | Access, a discount or a cosmetic while conditions are met |
| Spend | Pays a stated amount to a stated recipient | A product or service, with delivery and refund terms |
| Stake or lock | Places tokens in a specified contract | A defined temporary right and a clear release path |
| Sponsor | Funds tasks, content or an event | Useful work and an honest record of funded rewards |

A single app can support several communities through a reviewed list of tokens. Record each network, address, decimals and benefit; never identify a token by its symbol alone. Add one community first so users can understand the rules.

Holding benefits do not require the app to take custody. Spending transfers ownership. Locking introduces contract and withdrawal obligations. Do not describe all three as simply "connecting your wallet."

Payment utility also creates a practical question: what will the recipient do with the tokens? Product pricing, refund reserves and any later selling need a plan. Accepting a thinly traded token does not make it liquid, and a displayed price is not a guaranteed sale quote.

## 5. How we learned to build on Doma

Our projects offer reusable lessons, including mistakes worth avoiding:

- **Launch Wars:** begin with an official implementation. Its launchpad adapter records the Doma CLI version used to identify contract interfaces and separates launchpad trading from graduated markets. Recheck current sources before reusing old addresses.
- **Model Kombat:** prove what happened. An approval, an order and a completed swap are different events. Trading volume is not realized profit. The tracking work required receipts, attribution checks, cached verified history and recovery when one account failed.
- **Domain Kitchen:** keep the product entitlement separate from the payment attempt. Its shop design ties each verified payment to one delivery and handles retries without charging twice. This does not certify that every hosted payment feature is live.
- **Model Kombat 2:** keep one specification and clear ownership between art, copy, game rules and backend work. Its current player build is development-only; a finished component is not a production release.

The appendix identifies the [local implementation evidence](SOURCES.md#lessons-verified-in-our-repository), including files not yet published.

The method was not "ask AI and trust the answer." We read official docs and SDKs, found the relevant contracts and data, compared real transaction evidence, wrote narrow tests, and corrected assumptions when the evidence disagreed. Your first project can use the same method on a much smaller scale.

Public inspiration is useful too. [DomaPunks](https://domapunks.com/auction) shows an NFT auction interface. [Gochujang](https://gochujang.com) is a community-supplied inspiration link whose current behavior we could not independently inspect in this review. [MillionPixelGrid](https://millionpixelgrid.com/) is a historical token-use example: its site now says the launch was unsuccessful and pixel placement is closed. Check current status before copying a project's mechanics.

## 6. Your first build, step by step

### Step 1: Write a tiny brief

Name the user, the problem, one feature and how you will know it works. For example: "A holder can find a token's correct address and market status without searching Discord." Decide what stays outside the first version.

### Step 2: Give your AI sources and boundaries

Use this starter prompt with any of the idea prompts above:

> Help me build a small Doma app for [user] that solves [problem]. Read the current official docs and explain your plan in simple language. List the exact data sources and anything still unverified. Start with labelled sample data and a read-only version. Do not invent API fields, contracts or token rights. Keep secrets out of client code and Git. Do not trade, bridge, deploy contracts or change DNS without my explicit instruction. Explain how I can test each step.

The Doma skill can give compatible AI tools more protocol context:

```sh
npx skills add d3-inc/doma-skill
```

Read its instructions and prerequisites before use. The skill's CLI can also move funds and change DNS; installing it is not permission to perform those actions. A read-only prototype or public-address lookup does not need your main wallet's private key. Never paste a seed phrase or signing key into chat. [Official skill](https://github.com/d3-inc/doma-skill)

### Step 3: Prove one data read

Ask the AI to show one real response and explain every displayed value. Confirm the network, exact token, decimals and units. Keep API keys in server-side configuration. The currently published API reference and older code can use different endpoint paths; verify the endpoint you actually use rather than mixing examples.

Missing data should say "unavailable" with a timestamp. It must not silently become a zero balance or a successful check. Use sample responses to develop the UI while access is being configured.

### Step 4: Build one complete user journey

Make the page usable on a phone. Provide loading, empty and error states. Have somebody unfamiliar with the project try it. Ask what they expected and where they became confused before adding more features.

### Step 5: Add only the wallet behavior you need

Reading an address, signing in, approving spending and paying are separate actions. For membership, verify address control and the qualifying balance on the server. For payments, verify finality, chain, payer, asset, recipient and amount against the saved quote, then grant once per transfer.

Test a rejected signature, wrong network, changed wallet, failed request, duplicate receipt and refresh after broadcast. An uncertain payment needs recovery, not another automatic payment request. Use fixtures or supported test deployments before enabling real funds.

### Step 6: Make the boring parts reliable

Save progress, retry bounded failures and process new events without repeatedly scanning everything. Use ordinary scheduled scripts for routine jobs. AI can help write them; running the finished script need not consume model credits. Keep enough logs to explain a failed update without exposing secrets.

### Step 7: Test willingness to pay

Ask a prospective customer which feature saves time or earns their trust. Offer a small pilot with a clear deliverable. Estimate hosting, data, support and AI-tool costs before setting a price. Revenue is not profit, and a token reward funded by somebody else is not recurring customer demand.

## 7. Useful links, with a purpose

| Resource | Use it for |
|---|---|
| [Doma developer docs](https://docs.doma.xyz) | Protocol concepts and integration documentation |
| [Doma AI skill](https://github.com/d3-inc/doma-skill) | AI instructions, CLI references and examples |
| [Doma MCP](https://mcp.doma.xyz) | Connecting supported AI tools to Doma; follow its actual authorization flow |
| [Orderbook SDK](https://www.npmjs.com/package/@doma-protocol/orderbook-sdk) | Whole-domain NFT listings and offers, not a general fractional-token swap SDK |
| [Doma app](https://app.doma.xyz) | The supplied API-key setup route: Account → Developers; verify current labels |
| [Doma explorer](https://explorer.doma.xyz) | Inspecting contracts, addresses and transaction evidence |
| [Claude Code](https://claude.com/product/claude-code), [Codex](https://chatgpt.com/codex), [Cursor](https://cursor.com) | Writing, explaining and testing your app; choose one to start |
| [GitHub](https://github.com) | Source history, README, issues and collaboration |
| [Cloudflare](https://cloudflare.com), [Vercel](https://vercel.com) | Hosting and server functions; check current limits and commercial terms |
| [Supabase](https://supabase.com) | Accounts and application data when a database is needed |
| [Doma strategy tutorial](https://www.youtube.com/watch?v=pBSNLQKKWqQ) | Doma's introduction to MCP trading and custom strategies |
| [AgentRoot introduction](https://blog.agentroot.io/the-agentic-domain-part-1-1-000-domains-doma-xyz-are-now-agent-ready/) | A specific approach to domain discovery by agents |

Choose tools for the job: MCP connects an agent; hosting runs your app; a database stores its records. Current access limitations and source details are in [the research appendix](SOURCES.md).

## 8. Good second projects

Once a simple product has users, consider quote previews, embedded swaps, liquidity-position tools or more complete accounting. Some protocols offer integrator fees, but those require a supported integration and explicit terms; they are not automatic Doma revenue. [0x fee integration](https://docs.0x.org/evm/0x-swap-api/guides/monetize-your-app-using-swap)

Custom custody, staking contracts, escrow, token-backed random packs and profit calculations need additional review. They are not a good shortcut to a first demo. A usable free prototype, clear benefit and reliable payment journey provide a better foundation.

## Pick one and show us

Post your idea, who it helps and the smallest version you want to build. Share a screenshot or demo when it works. Tell the community whether you need a tester, designer, domain partner or help with one specific integration.

