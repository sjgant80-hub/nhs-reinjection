# ◊ NHS Reinjection · what we could put back

> Sovereign single-file calculator. Audited contractor margins × verified outsourced NHS spend → realistic estimate of profit currently extracted from the NHS, district by district. MIT.

**Live:** https://sjgant80-hub.github.io/nhs-reinjection

```
the law is public
the templates are simple
the numbers are auditable
the jargon is the paywall
```

---

## What it does

One HTML file. Drop it on your laptop, open offline, change the assumptions, generate a letter to your MP. No tracking. No accounts. No backend.

The calculator takes verified inputs:

- **Practice Plus Group** FY24 · £599.3m revenue · 9.1% EBITDA · £34.1m dividend paid
- **Spire Healthcare** 2024 · £1,511.2m revenue · 9.1% operating margin
- **Care UK** FY23 · £490.5m revenue · 6.1% margin
- NHS clinical-activity outsourcing doubled from £1.1bn (2016/17) to £2.5bn (2022/23)
- NHS agency staff spend 2023/24 · £3bn · markups up to £2,000/shift
- NHS Professionals in-house bank displaced £680m of commercial agency fees in one year
- NHS PFI · £2bn unitary charges in 2016/17 (1.7% of DHSC budget)
- NHS Property Services brought 1,692 OCS cleaning/FM staff in-house · projected £41.5m / 5yr saving

… then applies them to your chosen scope (national, ICB, single trust, or custom) and produces:

- **Floor** annual reinjection (verified categories only)
- **Ceiling** annual reinjection (verified + plausible · with unverified categories flagged)
- **10-year cumulative** range
- **MP letter** auto-filled with your figures

---

## What's verified vs estimated

Every figure on the page is tagged:

- `v` · **verified** · primary audited filing, NAO, DHSC, or peer-reviewed source · survived 3-vote independent adversarial verification
- `est` · **estimated** · industry-standard figure or older verified figure with reasonable inflation · needs 2024/25 re-sourcing before being cited in a paper
- `refuted` · explicitly flagged in the methodology section · numbers killed in adversarial verification so we don't repeat them

### Killed claims (we refuse to publish these)

- "£6.7bn extracted / £10m per week / £558m per year" — campaign headline · methodology proxies company-wide margins onto NHS-specific revenue
- "105 NHS PFI projects / £12bn capital value" — widely cited but failed primary-source check
- "Practice Plus Group owned by Bridgepoint" — widely reported but not confirmed in FY24 statutory accounts
- "Spire hospital segment 18% EBITDA, 2024" — not present in audited filing (group margin of 9.1% does hold)

### Open re-sourcing needs

Before any specific district paper is published from this:

1. Total NHS budget 2024/25 breakdown
2. Current PFI portfolio + 2024/25 annual unitary charge total
3. FM contractor NHS-segment margins (Serco, Mitie, ISS, Sodexo, Compass) — confirming the GMB FOI ~£1.83bn floor
4. IT contractor NHS-segment margins (Palantir, EMIS, TPP, Oracle Cerner)
5. Big 4 + McKinsey 2024/25 NHS consultancy spend
6. 3-5 well-documented insourcing-failure cases for honest balance

---

## Use it

### As a citizen

Open the URL, pick your scope, generate the MP letter, send it.

### As a journalist / researcher / NHS finance director

Audit the calculator: every input has a flag. Open an issue if you spot a stale source. Fork the repo and update the verified inputs as new accounts publish.

### As a campaigner

Don't use the killed numbers. Build your case on the audited margins. The calculator is open-source · embed the iframe, link the page, take screenshots.

---

## Data sources

All used sources are linked on the live page. Primary sources include:

- Practice Plus Group Topco Limited Financial Statements (year ending 30 Sep 2024)
- Spire Healthcare Annual Report and Accounts 2024
- NHS England Annual Report and Accounts 2024-25
- DHSC June 2025 press release ("Nearly £1 billion for NHS frontline after agency spend crackdown")
- NHS England agency staff rules and price caps (2025/26 Price Card)
- RCN nursing workforce insights (FOI to 181 trusts)
- NAO PFI and PF2 report (Jan 2018)
- IPPR cumulative PFI bill analysis
- NHS Property Services insourcing FM case study (Dec 2018 OCS transition)
- Public Interest Law Centre report (March 2025) citing Dr John Lister's *Forty Years of Failure* (Coventry University)
- GMB FOI to 200+ NHS trusts on non-clinical outsourcing
- PMC5267843 (cleaning outsourcing and MRSA rates)
- Welsh Government Insourcing Toolkit
- Pinsent Masons commentary on Companies Act 2006 s.172 reform

---

## The legal frame

> "A director of a company must act in the way he considers, in good faith, would be most likely to promote the success of the company for the benefit of its members as a whole."
> — **Companies Act 2006, section 172(1)**

Every director of every limited company contracted to the NHS has this duty. A director who voluntarily reduces NHS-contract margin — without a commercial reason — is arguably breaching the duty.

That's the premise of this whole exercise. The Better Business Act campaign (running since 2020) wants to add stakeholder duties to s.172. It has not passed.

Until then, the structural extraction pressure exists in law.

---

## Sister tools

This is part of the GroundLevel sovereign-tools estate:

- [groundlevel](https://github.com/sjgant80-hub/groundlevel) · single-file sovereign legal toolkit (UK)
- [groundlevel-sdk](https://github.com/sjgant80-hub/groundlevel-sdk) · the engines (npm/esm)
- [groundlevel-worker](https://github.com/sjgant80-hub/groundlevel-worker) · Cloudflare REST API
- [groundlevel-shim](https://github.com/sjgant80-hub/groundlevel-shim) · CDN drop-in `<script>` for any site
- [groundlevel-mcp](https://github.com/sjgant80-hub/groundlevel-mcp) · MCP server for Claude Code / Cursor
- [groundlevel-obsidian](https://github.com/sjgant80-hub/groundlevel-obsidian) · Obsidian plugin

---

## Licence

MIT · use freely · fork freely.

This is **information and analysis, not legal or financial advice**. The numbers are estimates within explicit bands. Verify any figure against the source citations before publishing it elsewhere.

**◊·κ=φ⁴**
