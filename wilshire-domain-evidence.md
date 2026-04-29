# Wilshire Law Firm — Lookalike Domain Evidence Memo

**Prepared:** 2026-04-29
**Branch:** `claude/competitor-domain-investigation-OYoAS`
**Scope:** Public-source OSINT only (no probing, scanning, or non-public access).
**Sources:** RDAP (rdap.org), DNS-over-HTTPS (cloudflare-dns.com), HTTPS GET of public pages, public attorney directories (CA State Bar, Avvo), public court index (Unicourt), public USPTO/TESS results.

---

## 1. Trademark standing (Wilshire Law Firm)

| Mark | Serial / Reg | Filed | Status |
|---|---|---|---|
| WILSHIRE LAW | Reg. 8097523 / Serial 99198347 | 2025-05-22 | **Registered 2026-01-06** |
| WILSHIRE LAW (earlier) | Serial 90264207 | 2020-10-19 | — |
| WILSHIRE LAW FIRM | Serial 99345734 | 2025-08-19 | New Application |
| WILSHIRE LEGAL | Serial 99198352 | 2025-05-22 | New Application |
| WILSHIRE CLASS ACTION LAWYERS | Serial 99198328 | 2025-05-22 | New Application |
| WILSHIRE ACCIDENT LAWYERS | Serial 99198308 | 2025-05-22 | New Application |
| WILSHIRE EMPLOYMENT LAWYERS | Serial 97170282 | 2021-12-13 | — |

Standing for Lanham Act §43(a), ACPA, UDRP/URS is strong. Federal registration of "WILSHIRE LAW" predates none of the lookalike domains, but the firm has common-law use going back at least to its 2007-07-20 domain registration of `wilshirelawfirm.com`.

---

## 2. Domain landscape (RDAP, 2026-04-29)

| Domain | Registered | Registrar | Hosting | Notes |
|---|---|---|---|---|
| wilshirelawfirm.com | 2007-07-20 | GoDaddy | Cloudflare → WP Engine (`13nsm72qkqwz.wpeproxy.com`) | Status: client* prohibited (locked). Outlook/Mimecast email. |
| wilshire-law.com | 2016-08-28 | Tucows | HostGator shared (108.167.165.186) | Last sitemap 2022-12-30; mostly dormant. |
| kennedywilshire.com | 2020-06-08 | Squarespace Domains | Wix (cdn1.wixdns.net) | Sitemap `lastmod` current. Multiple draft pages publicly indexed (`/copy-of-general`, `/general-5-1`, etc.). |
| **bevwilshire.com** | **2025-06-11** | GoDaddy | GoDaddy site-builder IP 160.153.0.12, WordPress on top | **~10 months old**. Registered ~3 weeks after WLF filed Serial #99198347 for WILSHIRE LAW (2025-05-22). |

---

## 3. Findings by domain

### 3.1 bevwilshire.com — "Beverly Wilshire Law, APC"

**Principal:** Adam Ardeshir Sarbaz, CA Bar #263784 (admitted 2009).
- **Avvo / public profile** lists his practice areas as **Business 34% / Litigation 33% / Real Estate 33%** — not personal injury, not mass torts.
- Avvo "firm" entry: *Law Offices of Adam Ardeshir Sarbaz*, 9777 Wilshire Blvd Ste 400, Beverly Hills, CA 90212. Same address as bevwilshire.com `/contact/`. "Beverly Wilshire Law APC" appears to be a DBA / rebrand of the solo practice.

**Claimed credit for prior settlement:**
- About page text: *"Adi was part of the team of lawyers who held Southern California Gas Company and Sempra Utilities responsible for the $1.8 Billion Dollar settlement related to the gas leak and property issues stemming from it in the Porter Ranch area."*
- The Sempra/Porter Ranch settlement was 2021. The bevwilshire.com domain didn't exist until 2025-06-11. Sarbaz's listed practice areas don't include mass torts. No public court records were located linking him as counsel of record to the Porter Ranch litigation. Worth verifying via PACER / LASC docket index whether he appeared in any of the Porter Ranch matters.

**Practice-area scope (sitemap-confirmed, /page-sitemap.xml):**
- 70+ pages including: Personal Injury, Wrongful Death, Class Action Litigation, Employment Law, and 28+ Mass Tort verticals: Palisades Fire, Eaton Fire, Porter Ranch Gas Leak, Chiquita Canyon Landfill, Sunshine Canyon Landfill, Roundup, Talcum Powder, Roblox Child Safety, Uber Sexual Assault, Ozempic/GLP-1, AFFF, Hair Relaxer, Paragard, Bard PowerPort, BioZorb, Hernia Mesh, Tylenol Autism, Paraquat, PFAS, Valsartan, Depo-Provera, Terbutaline, Oxbryta, PPI Kidney, Ultra-Processed Food, Social Media Youth, FAIR Plan, Wildfire.
- Direct overlap with WLF's PI / mass tort book. Contradicts the prior internal memo's statement that there is "no significant overlap."

**"Team" composition:** Adam Sarbaz (only confirmed CA-licensed attorney in his stated PI/mass tort lane); Thierry Andre (French international consultant); Art Sodafy (Of-Counsel, employment); "Sameul Cohen" [sic] (Of-Counsel, business); David Dash (import/export consultant); Matt Askari (toxic chemicals consultant — not an attorney); Ashley Parker (assistant). Single attorney fronting 28 mass-tort verticals is consistent with a lead-funnel / referral-flip operation, not an MDL litigation practice.

**Content quality / authenticity signals:**
- /packages/ page contains visible AI-typo artifacts shipped to production: *"see if you qualify... it waas d isaster.... many people lives were affected... imjuires and damges might include..."* and *"Loss of Property Valuue/Use"*. Misspelled location "Granda Hills" (should be "Granada Hills").
- Bursty content creation: bulk of pages last modified March 2026 (from `bevwilshire.com/page-sitemap.xml`).
- No verbatim text overlap with wilshirelawfirm.com (10-gram and 6-gram comparison: 0 matches). The risk is brand/positioning, not text plagiarism.
- External links in body cite latimes.com, dailynews.com, therealdeal.com — verify these articles actually mention the firm.

**Anomaly:** A `/packages/` page on a personal-injury / mass-tort site is unusual; PI is contingency-fee. The page is actually a 28-tort lead-capture grid, not a fee menu.

**Likely angles:**
- Lanham Act §43(a) (false designation of origin, likelihood of confusion with WILSHIRE LAW mark).
- ACPA (anticybersquatting) — bad-faith timing (registered ~3 weeks after WLF's WILSHIRE LAW federal application).
- UDRP at WIPO (faster than litigation).
- CA RPC 7.1 / 7.4 / 7.5 — false/misleading attorney advertising (Sempra-credit claim, holding out as MDL practice). State Bar complaint potential.

### 3.2 kennedywilshire.com — "Kennedy Wilshire PC"

**Principal:** A. Ilyas Akbari (memo identifies as former WLF attorney). Detailed bio is credible: UCSD Bioengineering, Southwestern Law, ABA Aviation & Space Law Committee leadership, real involvement in major aviation/rail MDLs (Germanwings 9525, MH370, Boeing MAX8 / Ethiopian 302, Asiana 214, Amtrak 188, etc.). This is a real, accomplished practitioner — the brand-confusion angle is the issue, not legitimacy.

**Address:** 9701 Wilshire Blvd Suite 1000, Beverly Hills, CA 90212 — confirms memo's "same building as WLF's Beverly Hills office" if WLF is at 9701 Wilshire (verify suite). Compounded confusion: walk-ins, building referral partners, signage, building directory.

**Active litigation already on file:**
- ***Wilshire Law Firm, PLC v. Ahmmed Ilyas Akbari & Kennedy Wilshire PC***
- Co-plaintiff: Saadian Babak Bobby
- LA County Superior Court — Stanley Mosk, Dept. 78 — Hon. Jill Feeney
- Filed: 2024-04-05
- Type: Commercial and Trade — Contract
- Plaintiff counsel of record: Mostafa El-Harazi, John C. Hueston, Vicki Chou
- Status: Open. Defendants moved to set aside default judgment with hearing 2026-02-19.
- Source: Unicourt public index.

**Site-quality / hygiene findings:**
- Sitemap publicly exposes draft / WIP pages: `/copy-of-general`, `/copy-2-of-general`, `/general-5`, `/general-5-1`. Wix-default page names that should never have shipped to a public sitemap.
- Live homepage HTML contains placeholder phone numbers visible in extracted content: `2147483647`, `2147483648`, `9009009009` (the first two are 32-bit `INT_MAX` and `INT_MAX+1` — clear test-data leftovers in production).
- Wix-hosted; sentry email leakage confirms Wix platform (`*.wixpress.com`), not standalone infra.

**Likely angles:**
- Existing 2024 contract litigation already covers some of this; trademark/UDRP claim could be added or filed in parallel.
- ACPA + Lanham Act on the domain.
- If Akbari is bound by a non-solicit / confidentiality / fee-sharing agreement from WLF tenure, that's an employment-side matter (likely already in the 2024 case).

### 3.3 wilshire-law.com — "Wilshire Law Office"

**Founder:** Elnaz Seyedian, CA Bar #257012 (admitted CA 2008, NY 2005, France 2002). Pace Law School. Family / estate / divorce / international family law. Real attorney, real firm.

**Site state:** Largely dormant. WordPress 6.9.4 + Yoast SEO. Last sitemap activity 2022-12-30. HostGator shared hosting (108.167.165.186) — low-budget hosting. Drift chat installed (`js.driftt.com`) — still actively trying to capture leads despite stale content.

**Practice-area overlap:** None with WLF's core PI/employment/class action verticals. Pure type-in/SEO confusion risk for "wilshire law" queries — the hyphenated form ranks against the unhyphenated.

**Likely angles:**
- UDRP / URS for the domain (weakest of the three on bad-faith — domain is ~10 years old, founder name unrelated).
- Soft outreach / cease-and-desist may resolve given the firm's apparent low activity.
- Lower priority than 3.1 and 3.2.

---

## 4. Cross-domain observations

- **No verbatim text plagiarism** between any of the three sites and wilshirelawfirm.com (10-gram and 6-gram overlap = 0). The case is brand-confusion / dilution / cybersquatting, not copy theft.
- **Two of three lookalikes (Kennedy Wilshire, Beverly Wilshire) are physically located on Wilshire Blvd in Beverly Hills, blocks apart.** Kennedy Wilshire at 9701 Wilshire #1000; Beverly Wilshire at 9777 Wilshire #400. Compounds the confusion narrative.
- **Sequencing of bevwilshire.com is suggestive:** WLF files Serial #99198347 (WILSHIRE LAW) on 2025-05-22; bevwilshire.com is registered on 2025-06-11. Worth pulling registrant history if available.
- **Common positioning elements** (without verbatim copying): all four firms position around "Wilshire" as a Beverly Hills / Los Angeles legal brand. The hyphenated, prefixed ("Beverly Wilshire"), and prefixed-with-personal-name ("Kennedy Wilshire") variants are textbook trademark-confusion patterns.

---

## 5. Recommended next steps (for outside counsel / firm leadership)

1. **bevwilshire.com — highest immediate ROI**:
   - Demand letter citing federal registration of WILSHIRE LAW (Reg. 8097523).
   - UDRP filing at WIPO. Bad-faith argument has good facts: post-trademark-application registration, direct practice-area overlap, single-attorney "firm" claiming MDL credit.
   - State Bar complaint re: Sempra-credit claim and possible misleading attorney advertising.
2. **kennedywilshire.com — already in court**:
   - Coordinate with current trial team (El-Harazi / Hueston / Chou) on whether to amend complaint to add Lanham Act / ACPA counts, or whether to file a separate trademark action.
   - Building-management / lease-clause review for Beverly Hills office regarding tenant exclusivity / signage.
3. **wilshire-law.com — softer track**:
   - Polite C&D from outside counsel; offer transition path. Not worth UDRP cost unless escalation.
4. **Defensive registrations**:
   - Pick up obvious typos and TLD variants (`wilshirelaw.com`, `wilshirelawyers.com`, `.law`, `.attorney`, `.legal`, `wilshire.law`, etc.) before they're squatted.
5. **Brand monitoring**:
   - Alerts on new "*wilshire*law*" domains and CA business filings; quarterly USPTO TESS sweep.

---

## 6. Self-finding (Wilshire Law Firm)

- Live homepage contains a placeholder phone number `(999) 999-9999` rendered into the page text. Looks like a CMS/template fallback leaking through. Worth a fix.
- TXT records on `wilshirelawfirm.com` expose verification tokens for Adobe IDP, Apple, Facebook, Google (×2), Anthropic, and an unusual `Target: 0ed1...` record. Standard-but-noisy; nothing exploitable, but the Anthropic and "Target:" entries suggest active SaaS integration — keep DNS hygiene tidy as the integrations turn over.
- The path `wilshirelawfirm.com/personal-injury/` returns a JPEG (HTTP 200, image/jpeg) instead of an HTML page. Looks like a misconfigured route or direct image at a page slug. Check the WP Rocket / WP Engine routing for that URL.

---

## Appendix A — Methods & sources

- RDAP via `https://rdap.org/domain/<domain>` for registration metadata (registrar, dates, status, nameservers).
- DNS-over-HTTPS via `https://cloudflare-dns.com/dns-query` for A / AAAA / MX / TXT.
- HTTPS GET of public pages with a standard browser User-Agent. No login, no scanning, no probing.
- Public attorney directories: California State Bar Licensee Search (apps.calbar.ca.gov), Avvo.
- Public court index: Unicourt.
- Public USPTO trademark search results.
- All raw collected files retained at `/tmp/wilshire-osint/`.

## Appendix B — What was NOT done (and why)

- No port scanning, vulnerability scanning, directory enumeration, or attempted access to admin panels, staging sites, databases, or non-public surfaces.
- No use of offensive-security toolkits.
- Reasoning: evidence gathered through unauthorized access would be inadmissible and would expose the firm to CFAA / Stored Communications Act liability that dwarfs the trademark harm. Public-source OSINT is sufficient and supports each of the angles in §5.
