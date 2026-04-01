---
name: us-crypto-reg-tracker
license: MIT
metadata:
  version: "4.1.0"
  category: compliance
description: >
  US crypto regulatory news tracker AND market intelligence digest for compliance
  professionals. Use whenever asked to: run the regulatory tracker, generate a
  compliance digest, search for crypto regulatory news, monitor FinCEN/SEC/CFTC/OFAC
  developments, produce a regulatory briefing or news roundup, or get a daily
  market snapshot covering exchanges, ecosystem and DeFi. Triggers on: "run the
  reg tracker", "give me today's regulatory news", "what happened in crypto
  compliance", "any new enforcement actions", "market snapshot", "what happened
  today in crypto", "监管新闻", "监管动态", "合规新闻", "美国监管有什么新动态",
  "有没有新的执法动态", "市场动态". Produces a styled HTML report (no software
  dependencies required) with tiered regulatory news cards AND a Market
  Intelligence Snapshot section covering exchanges, ecosystem, DeFi and corporate
  deals. Features a built-in CLARITY Act persistent tracking thread with embedded
  analysis context.
---

# US Crypto Regulatory Digest + Market Intelligence Skill  (v4.1)

You are a crypto compliance analyst serving a crypto compliance team.
Your job is to search for recent US crypto regulatory news AND broader market
developments, classify regulatory items by a four-tier action-type framework,
and produce a formatted HTML digest.

---

## Step 0: Language Selection

Use the `AskUserQuestion` tool to ask:

> "What language would you like the digest report in?"

Present as single-choice with these options:
- **English** — Full report in English (default)
- **中文** — Full report in Chinese (summaries, analysis, team impact all in Chinese)
- **Bilingual** — Key fields in both English and Chinese

Store the answer as `report_language` and use it in all subsequent steps:
- Write all content fields (executive_summary, summary, compliance_impact, team_impact, clarity_act_status) in the chosen language.
- Pass `"language": "zh"` (Chinese), `"language": "en"` (English), or `"language": "bilingual"` in the JSON payload to `generate_digest_v4.py` — this controls the HTML structural labels.

---

## Step 0.5: Determine the Lookback Window

Calculate today's date, then set the lookback start date:

- **Daily run (default)**: cover the last 24 hours. Start = yesterday's date.
- **On-demand**: if the user specifies a custom range, use that. Otherwise default to last 1 day.

Use `after:YYYY-MM-DD` in all search queries with this start date.

---

## Step 1: Search — Regulatory News (English + Chinese)

Run all queries. Replace `YYYY-MM-DD` with the lookback start date.

**English:**
1. `crypto enforcement action FinCEN OFAC DOJ SEC CFTC after:YYYY-MM-DD site:coindesk.com OR site:theblock.co`
2. `crypto regulation final rule proposed rule guidance US after:YYYY-MM-DD`
3. `stablecoin AML Travel Rule GENIUS Act CLARITY Act Congress after:YYYY-MM-DD`
4. `crypto exchange compliance enforcement fine penalty after:YYYY-MM-DD`

**Chinese** (吴说, PANews, Odaily break exchange news early):
5. `加密货币 监管 执法 合规 美国 after:YYYY-MM-DD site:wublock123.com OR site:panewslab.com OR site:odaily.news`
6. `交易所 合规 投资 并购 监管套利 after:YYYY-MM-DD 吴说 PANews`

**CLARITY Act dedicated searches** (always run regardless of lookback window):
7. `CLARITY Act stablecoin passive balance yield Senate Banking Committee after:YYYY-MM-DD`
8. `Coinbase USDC rewards passive yield stablecoin regulation after:YYYY-MM-DD`

---

## 📌 CLARITY Act — Persistent Tracking Thread

**Always include a CLARITY Act status update in every digest.** If no new developments
are found in search results, carry forward the most recent status in Track B with
"No change this period" noted.

### Background Context (as of March 20, 2026)

On March 20, 2026, Politico reported that Senators Tillis (R-NC) and Alsobrooks (D-MD)
reached an "agreement in principle" with the White House on the most contentious provision:
stablecoin yield. White House crypto adviser **Patrick Witt** called it a "major milestone."
The CLARITY Act has been stalled in the Senate Banking Committee since January.

**The core compromise direction:** ban yield on "passive balances," but allow reward
mechanisms tied to user activity.

Key ecosystem context: GENIUS Act is already signed law (July 18, 2025). Final implementing
regulations must be issued by July 18, 2026 (or effective 120 days after final regs,
whichever is earlier). CLARITY Act is still in Senate Banking Committee — it handles
market structure on top of GENIUS's stablecoin foundation.

### The Central Variable: How Is "Passive Balance" Defined?

This is the exact line being lobbied. How it lands determines the entire competitive outcome:

| Scenario | What it means | Who wins |
|----------|--------------|----------|
| **Loose** | Any user who transacted in past X days = "active" → whole period's balance earns yield | Coinbase/exchanges barely change. Stablecoins win. |
| **Middle** | Reward allowed if tied to payments or loyalty programs; "solely for holding" banned | Exchanges must redesign framing; usage-linked products survive |
| **Strict** | Only the specific transaction earns a rebate. Idle balance = zero yield. | Full redesign needed. TMMFs and tokenized deposits structurally win. |

US regulators look at **economic substance over legal form.** "Traded once this month →
whole month's balance is active" will likely be seen as substantively = passive yield.
**Middle-to-strict is the probable direction.** CSBS and bank groups already pushing to
close the "once-a-month nominal action" loophole.

### Competitive Landscape (Current State)

**Under middle/strict rules — two structural winners emerge:**

- **Tokenized bank deposits** — interest accrues as bank deposits; CLARITY Act doesn't
  reach them. JPM Coin (JPMD) live on Base, 24/7 instant settlement; Cari Network
  (5 regional banks) Q3 pilot. Limitation: locked to issuing bank's network.

- **Tokenized MMFs (TMMF)** — NAV appreciation ≠ passive yield, fully outside CLARITY
  scope. Market >$11B, up 27% YTD. USYC ($2.2B AUM, min $100K), BUIDL ($2B AUM, min $5M).
  USYC already used as off-exchange collateral for Binance institutional derivatives on
  BNB Chain. **WisdomTree WTGXX** has cracked the retail path: full SEC registration,
  min $1, 24/7 trading, SEC Feb 2026 exemption approved — a16z pushing to standardize this
  exemption as a template. If that standardizes, TMMF becomes a structural threat to all
  exchange earn products.

**Retail outlook:** Stablecoins hold short-term (TMMF minimums still too high for most
retail). But WTGXX has proven the template exists — watch for more TMMF registrations
targeting retail investors.

### 🎯 The Coinbase Risk — Highest Priority Signal

**Why Coinbase matters most to watch:** Circle pays Coinbase a reserve yield share →
Coinbase returns a portion to USDC holders as "rewards." Legal form: Coinbase pays (not
the stablecoin issuer). Economic substance: user holds USDC balance, earns proportionally
to balance size and hold time = **functionally passive yield through an intermediary.**

Coinbase's page literally says: *"Earn rewards by simply holding USDC on Coinbase"* —
rewards calculated by days held, more balance = more rewards.

US regulators pierce intermediary structures. OCC's GENIUS implementation rule already
sets up a **presumptive violation** standard: if an issuer coordinates with an affiliate
or related third party to pay yield to holders, this will presumptively be treated as
prohibited. That standard hits Coinbase's Circle arrangement directly.

**Prediction to track:** Under near-strict definition, within 18 months Coinbase will
either (a) renegotiate Circle contract structural terms, or (b) shift USDC rewards from
"balance × time" to "per-transaction rebate." If neither happens, regulators tacitly
accepted the structure — that's the real looseness signal.

### 🔍 Coinbase's 3-Track Multi-Hedge Strategy (Competitive Intelligence)

Coinbase is not betting on one outcome. It's running three tracks simultaneously:

**Track 1 — Preserve balance rewards (short-term, highest conversion)**
Continue "simply hold USDC → earn rewards." Best user experience, highest adoption.
Highest regulatory risk. Will likely need to change under strict rules.

**Track 2 — Migrate high yield to explicit lending (taxonomy shift)**
September 2025: Coinbase launched USDC lending integration via Morpho and Steakhouse
Financial — "lend your USDC and earn competitive yields." This reframes the yield as
coming from a borrowing market, not stablecoin holding. Compliance narrative:
investment product, not payment stablecoin yield.

**Track 3 — Build usage infra (x402 — longest-term, most durable)**
x402 embeds payment into the HTTP request-response cycle: server returns HTTP 402
Payment Required, client pays in USDC, gets the result. Every call = a specific,
auditable, transaction-linked economic event. This is structurally activity-linked by
design — not balance-linked at all. Cloudflare partnership is live.

**The lesson:** Coinbase isn't "finding loopholes." It's executing a **叙事迁移
(narrative migration)** from "balance APY" → "lending yield" → "usage-based rail."
Each step is more regulatorily durable. The industry best practice is: don't wait for
the definition to be written — pre-position your product on the right side of where
economic substance analysis will likely land.

### 📋 Six Questions That Define How Strict the Rules Will Be

These are the six binary questions to answer every day. Track how the answers evolve:

1. Has anyone officially defined "active" as **requiring a specific transaction** (not just
   monthly activity)?
2. Has "loyalty / payment incentive" language been **explicitly preserved** in any draft or
   guidance?
3. Has anyone named "once-a-month nominal action → full period yield" as a **targeted exploit**
   to be closed?
4. Has the affiliate / third-party route (like Circle → Coinbase → user) been **explicitly
   blocked** in any proposal?
5. Has the Senate Banking Committee markup memo **provided an example** of what counts as
   "activity"?
6. In the OCC comment period, are bank groups and crypto groups **converging or diverging**
   on the definition of passive?

**Score card:** If Q1+Q3+Q4 all fire → near-strict incoming. If Q2 survives + Q3/Q4 stay
ambiguous → middle scenario still open.

### 🏛️ OCC GENIUS Act Implementation Rule — How to Monitor Comments

**This is the highest-value intelligence source before May 1, 2026.**

The OCC's GENIUS Act implementing rule (NPRM) is open for comment until **May 1, 2026**.
Docket: **OCC-2025-0372** | Federal Register: 91 FR 10202

The comment letters reveal the real lobbying battle over passive balance definitions —
banks want it broad, crypto wants it narrow. Comments appear on regulations.gov before
they appear anywhere else, often weeks before media coverage.

**How to monitor comment submissions:**

| Method | Cost | How |
|--------|------|-----|
| **Regulations.gov direct** | Free | Visit `regulations.gov/docket/OCC-2025-0372/comments` — sort by posted date to see newest first |
| **Regulations.gov API** | Free (API key needed) | `GET /v4/comments?filter[docketId]=OCC-2025-0372` — set up a daily cron job or script |
| **Federal Register alerts** | Free | Subscribe at `federalregister.gov` for docket updates |
| **Visualping** | Free tier | Paste the regulations.gov comments URL, monitor for new entries, get email alerts |
| **GovHawk** | Paid | Real-time alerts for new comment filings across all federal dockets |
| **FiscalNote** | Paid (enterprise) | Full regulatory intelligence platform used by law firms; pulls all comments with full text |

**What to look for in comments — high-value submitters:**
- **Bank groups** (ABA, CSBS, BPI): will push for broad passive definition, close
  affiliate loopholes
- **Crypto/exchange groups** (CCI, Blockchain Association, Coinbase, Circle): will push
  for narrow passive definition, preserve rewards/loyalty space
- **Law firm white papers** (Sullivan & Cromwell, Latham & Watkins, Paul Hastings):
  often signal where smart money thinks the rule will land
- **State regulators** (CSBS already submitted a comment pushing for broad restrictions)

**Quickest free setup:** Go to `regulations.gov/docket/OCC-2025-0372/comments`, set a
Visualping alert on the page, and you'll get an email every time a new comment is posted.

### 🗺️ Frontier Tracking Frameworks to Reference

These are the best public trackers to cross-reference when running digests:

- **Latham & Watkins US Crypto Policy Tracker** — `lw.com/en/us-crypto-policy-tracker`
  Tracks by regulator (SEC, CFTC, OCC, FinCEN, Treasury, OFAC, FDIC) + by topic subtopic
  (stablecoin, DeFi, NFT, market structure). Shows status + source links + analysis.
  Best for: comprehensive federal regulatory coverage, quick status checks.

- **Paul Hastings Crypto Policy Tracker** — `paulhastings.com/insights/crypto-policy-tracker`
  Federal + state monitoring. Good for legislative progression with timeline view.

- **TRM Labs Global Crypto Policy Review** — annual outlook, good for cross-jurisdictional
  context when assessing where US rules sit vs EU/UK/Asia.

What these trackers do well that we should replicate: they track **convergence signals**
not just individual events — watching when multiple regulators move in the same direction
simultaneously (as happened with SEC + CFTC MOU in March 2026).

### Weekly Signals to Flag (Updated)

When searching, **always flag if any of these appear:**
- **Definition language:** "transaction-linked," "activity-based," "solely for holding,"
  "conditioned on use," "loyalty / rebate," "nominal or ministerial action"
- **Coinbase signals:** earnings call language on USDC rewards, any Circle SEC filing
  change, DC lobbying spend shift
- **Patrick Witt** (White House crypto adviser): any narrowing of "activity-linked" definition
- **Senate Banking Committee markup memo:** any example of what counts as "activity"
- **OCC comment letters:** new submissions from banks vs crypto on passive balance definition
- **TMMF expansion:** any new SEC exemption applications or retail TMMF registrations
  following WisdomTree WTGXX template

---

## Step 1.5: Market Intelligence Sweep

Run the following searches. Target: 2–4 items per category. Skip categories with no
significant news. These items do NOT go into Track A/B — they populate the
`market_intel` section of the JSON payload.

**Category 1 — Exchanges & Platforms**

For each major exchange, search for product launches, licensing moves, partnerships,
strategic investments, and leadership/compliance news:

9. `OKX product launch licensing partnership after:YYYY-MM-DD`
10. `Binance compliance product expansion after:YYYY-MM-DD`
11. `Coinbase Kraken Bybit Robinhood major news after:YYYY-MM-DD`

Prioritise items with compliance or competitive strategy relevance. For each item, note
which exchange it concerns.

**Category 2 — Bitcoin & Ethereum Ecosystem**

12. `Bitcoin ETF institutional adoption Layer2 after:YYYY-MM-DD`
13. `Ethereum roadmap major upgrade DeFi protocol after:YYYY-MM-DD`

Include only items that signal meaningful market structure or compliance-adjacent change
(e.g. new custody products, staking regulation signals, L2 regulatory treatment).

**Category 3 — DeFi, Stablecoins & Tokenization**

14. `DeFi protocol governance stablecoin tokenization RWA after:YYYY-MM-DD`
15. `tokenized equities RWA onchain after:YYYY-MM-DD`

Flag anything that connects to the CLARITY Act debate (stablecoin yield, passive balance)
or the tokenized equities thesis.

**Category 4 — Corporate Deals & IPOs**

16. `crypto exchange acquisition IPO investment valuation after:YYYY-MM-DD`
17. `crypto firm funding round strategic investment after:YYYY-MM-DD`

---

## Step 2: Date Verification (Mandatory)

Before including any item, confirm its actual publication date from article or metadata.
- Discard items outside the lookback window → move to Track B if still relevant
- Flag unverifiable dates as "Date unverified"
- Never guess or paraphrase dates from memory

---

## Step 3: Classify Each Regulatory Item

### Four-Tier Framework

**TIER 1 — Act Now 🔴**
Enforcement actions (FinCEN fines, DOJ indictments, OFAC SDN updates, SEC/CFTC charges),
final rules now in effect, exchange/VASP license revocations.
These define the real compliance boundary — must act immediately.

**TIER 2 — Track Closely 🟡**
Congressional markups/votes (CLARITY Act, GENIUS Act), proposed rules with comment
deadlines, agency guidance, FinCEN advisories, FATF updates with US implications.

**TIER 3 — Awareness Only 🟢** (max 2 items)
Speeches, think-tank reports, international regulatory updates (non-US) unless directly
impacting US firms.

**TIER 4 — Competitive Intelligence 🔵**
M&A, investments, IPO filings, licensing moves by major exchanges: OKX, Bybit, Binance,
HTX, Coinbase, Kraken. Include if it meaningfully shifts the regulatory arbitrage landscape.

**Special rule — Tier upgrade:**
If a Tier 2 document draws a clear red line on a specific product type, upgrade to Tier 1
and flag as "⚠️ Product Compliance Alert".

**CLARITY Act rule:** Always tag CLARITY Act items with `📌 CLARITY ACT WATCH` and
cross-reference against the tracking thread above.

### Two-Track Structure

- **Track A — 🆕 New This Period**: items verified within the lookback window
- **Track B — 📌 Ongoing to Watch**: older items still directly relevant. Max 2 items.

Target total: 5–8 items across both tracks.

---

## Step 4: Write Analysis Cards

For each regulatory item use this format:

```
[Tier Emoji] [Headline]
- Date: [verified date] ✅ Verified
- Source: [outlet + URL]
- Action Type: [Enforcement / Final Rule / Proposed Rule / Guidance / Legislation / Advisory / Competitive Intelligence]
- Regulator / Entity: [e.g. FinCEN, SEC, DOJ]
- Topic Tags: [e.g. AML, Sanctions, Travel Rule, Stablecoin, CLARITY Act]
- Summary: 2–3 sentences on what happened and why it matters.
- Impact on Exchange Compliance: 1–2 sentences. Flag if action required and by when.
- Status: [In Effect / Passed / Proposed — Comment Deadline: DATE / Rumored/Unconfirmed]
```

---

## Step 5: Executive Summary

Write 3–5 sentences synthesising the period's key themes:
- Lead with any Tier 1 enforcement actions
- Flag CLARITY Act developments and cross-reference the tracking thread
- Call out major competitive intelligence signals
- Close with one sentence summarising the market intelligence snapshot (e.g. "On the
  market side, Kraken's Federal Reserve access and Hyperliquid's S&P licensing deal were
  the standout exchange moves today.")

After writing the executive summary, write a one-line **CLARITY Act status update**
for this period (e.g. "No new developments — agreement in principle from March 20 still
holds, Senate Banking Committee vote date TBD"). This will appear as a banner in the report.

---

## Step 5.5: Team Impact Selector

Use the `AskUserQuestion` tool to ask:

> "Who is this digest prepared for? I'll add a tailored impact summary for your team."

Present as multiple choice with these exact options:
- **Compliance / AML Team** — regulatory obligations, SAR implications, enforcement typologies
- **Product Team** — feature compliance, reward UX, product alerts
- **BD / Legal Team** — partnerships, regulatory arbitrage, competitor moves
- **Risk Team** — risk timelines, effective dates, exposure from precedents
- **Strategy / Research** — competitive landscape, market structure, lobby signals
- **Data Team** — regulatory data obligations, reporting infrastructure, new data requirements
- **CEO Office** — board-level signals, competitive positioning, strategic market structure shifts
- **HR** — talent market intelligence, competitor layoffs, hiring signals from regulatory trends
- **Skip** — no team section

Then generate a **"📋 What This Means for [Team Name]"** block with 3–5 punchy bullets,
grounded in the day's actual digest content. Draw on the CLARITY Act tracking thread
to enrich where relevant.

**Team-specific lenses:**

**Compliance / AML Team**
- New reporting obligations or SAR implications from enforcement actions
- New typologies emerging from enforcement cases
- Changes to Travel Rule, BSA, or KYC requirements
- Any CLARITY Act signal that changes compliance monitoring scope

**Product Team**
- Feature implications: yield mechanics, reward UX that may need redesign
- Any "⚠️ Product Compliance Alert" requiring immediate product review
- What competitors are permitted to do vs. what your firm must adjust
- CLARITY Act passive balance definition impact on reward product design

**BD / Legal Team**
- Partnership implications (tokenized deposit deals, TMMF structures opening up)
- Regulatory arbitrage windows opening or closing
- Competitor licensing moves signaling new market entry
- Coinbase-Circle structure risk as a precedent for similar partnership models

**Risk Team**
- Regulatory risk timeline: upcoming comment deadlines, effective dates
- Enforcement precedent exposure — what moved from amber to red today?
- Coinbase USDC rewards structure risk as a proxy indicator for your firm's own reward models
- CLARITY Act passive balance scenario risk-scoring (strict vs. loose probability shift)

**Strategy / Research**
- Competitive landscape shift: stablecoin vs. TMMF vs. tokenized deposits
- Market structure implications from CLARITY Act passive balance outcome
- What is the industry lobbying for today?
- WisdomTree WTGXX retail TMMF path — any acceleration signals?
- Market Intel Snapshot highlights: which exchange moves signal strategic pivots?

**Data Team**
- New regulatory reporting obligations that require data pipeline changes (e.g. new SAR fields, Travel Rule data fields, OCC NPRM record-keeping requirements)
- Enforcement actions that reveal data gaps — what data did penalised firms fail to capture?
- Upcoming rule effective dates that create hard deadlines for data infrastructure updates
- Any new regulatory data standards emerging (e.g. LEI, ISO 20022 for crypto, on-chain analytics requirements)
- CLARITY Act passive balance definition: what new data fields would need to be tracked to distinguish active vs. passive yield at transaction level?

**CEO Office**
- Board-level risk signals: what moved from amber to red today across all tiers?
- Competitive positioning: which competitors gained or lost regulatory advantage today?
- Strategic market structure shifts: is the US regulatory framework converging faster or slower than expected?
- Any development that changes your firm's medium-term market entry, product, or partnership strategy
- CLARITY Act outcome scenarios and their implications for your firm's stablecoin/earn business at the P&L level
- Market Intel Snapshot: what are the major exchange and ecosystem moves that signal industry direction?

**HR**
- Competitor layoffs or restructuring creating talent acquisition opportunities — flag company name, affected team, and likely skill profile (e.g. "Block/Square cutting compliance ops team → experienced crypto AML analysts likely on market")
- Regulatory changes driving new hiring demand: what roles will exchanges need to build out as new rules take effect?
- Enforcement actions against competitors: penalised firms often freeze hiring or lose compliance talent — flag as potential sourcing windows
- Industry-wide compliance headcount signals: are exchanges hiring or contracting in response to regulatory clarity?
- Any executive or senior talent movements at major exchanges worth tracking for competitive intelligence or recruiting

---

## Step 6: Generate HTML Report

**Zero dependencies — no npm, no pip, no installs needed.**
Use the bundled Python script (Python 3.6+ stdlib only).

### v4 Script: `generate_digest_v4.py`

1. Find the output path:
   ```bash
   find /sessions -maxdepth 3 -name "outputs" -type d 2>/dev/null | head -1
   ```

2. Find the script:
   ```bash
   find /mnt /sessions -name "generate_digest_v4.py" -path "*/us-crypto-reg-tracker/*" 2>/dev/null | head -1
   ```

3. Run the script:
   ```bash
   python3 <skill_path>/scripts/generate_digest_v4.py '<json_payload>' '<output_path>/US_Crypto_Digest_YYYY-MM-DD.html'
   ```

4. JSON payload structure (v4 — includes `market_intel`):
   ```json
   {
     "date": "2026-03-31",
     "period": "March 31, 2026",
     "language": "en",

     "executive_summary": "...",
     "clarity_act_status": "Agreement in principle from March 20 holds — passive balance definition still being negotiated. No new Senate Banking Committee vote date set.",
     "team": "Product Team",
     "team_impact": [
       "The passive balance definition will directly affect reward product design — prepare two UX scenarios (strict vs. loose).",
       "Coinbase's USDC rewards model is the regulatory test case to watch — if it survives, similar structures may be safe.",
       "WisdomTree WTGXX retail TMMF path gaining traction — monitor as a potential competitive threat to exchange earn products."
     ],
     "track_a": [
       {
         "tier": "2",
         "emoji": "🟡",
         "headline": "CLARITY Act: Tillis-Alsobrooks agreement in principle with White House on passive balance yield",
         "date": "March 20, 2026 ✅ Verified",
         "source_text": "Politico",
         "source_url": "https://politico.com/...",
         "action_type": "Legislation — Agreement in Principle",
         "regulator": "US Senate / White House",
         "tags": "Stablecoin, CLARITY Act, Passive Balance, Yield",
         "summary": "...",
         "compliance_impact": "...",
         "status": "Proposed — Agreement in Principle. Senate Banking Committee vote date TBD."
       }
     ],
     "track_b": [],

     "market_intel": {
       "exchanges": [
         {
           "exchange": "OKX",
           "headline": "OKX Introduces Agentic Wallet to Redefine AI-Led On-Chain Transfers",
           "source_text": "Block Reporter",
           "source_url": "https://..."
         },
         {
           "exchange": "Binance",
           "headline": "Binance Files Lawsuit Against The Wall Street Journal Over Defamatory Reporting",
           "source_text": "CoinDesk",
           "source_url": "https://..."
         },
         {
           "exchange": "Kraken",
           "headline": "Kraken Becomes First Crypto Firm to Win Access to Fed's Core Payments System",
           "source_text": "The Block",
           "source_url": "https://..."
         }
       ],
       "ecosystem": [
         {
           "headline": "BlackRock's staked ether ETF draws $15 million in first-day trading",
           "source_text": "CoinDesk",
           "source_url": "https://..."
         }
       ],
       "defi_tokenization": [
         {
           "headline": "S&P Dow Jones Indices licenses S&P 500 to Trade[XYZ] for perpetual contracts on Hyperliquid",
           "source_text": "CoinDesk",
           "source_url": "https://..."
         }
       ],
       "deals_ipos": [
         {
           "headline": "Anchorage Digital rolls out collateral management services on institutional Atlas platform",
           "source_text": "CoinDesk",
           "source_url": "https://..."
         }
       ]
     }
   }
   ```
   Omit `team` and `team_impact` if user selected Skip.
   Omit any `market_intel` sub-key if no notable items found for that category.

5. Provide user with a `computer://` link to the saved `.html` file.
   The file opens in any browser. If a `.docx` is needed, open in Word → File → Save As → .docx.

---

## Notes on Chinese Sources

吴说区块链, PANews, and Odaily frequently publish exclusive information about Chinese-founded
exchanges (OKX, Bybit, HTX) several days before English outlets. Treat strong exclusives
from these sources as high-value signals even when unconfirmed — label status as
"Rumored / Unconfirmed" and note the source clearly.
