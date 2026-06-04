
# LinkedIn Scraping: Legal Landscape and Ethical Considerations
## Structured Research Report — June 2026

---

## TABLE OF CONTENTS

1. hiQ Labs v. LinkedIn — Full Case History & Implications
2. LinkedIn Terms of Service Restrictions on Automated Data Collection
3. GDPR and CCPA Implications for Scraping LinkedIn Profiles
4. What Data Is "Public" on LinkedIn & What Courts Have Said
5. Ethical Scraping in the LinkedIn Context
6. Summary Risk Matrix
7. Sources & Legal Citations

---

## 1. HIQ LABS v. LINKEDIN — FULL CASE HISTORY AND IMPLICATIONS

### Overview

hiQ Labs, Inc. v. LinkedIn Corp. is the single most important US case on the legality of scraping
publicly accessible web data. It was litigated over five years across three levels of federal court
and ended in a settlement in late 2022.

**Full citation**: hiQ Labs, Inc. v. LinkedIn Corp., 938 F.3d 985 (9th Cir. 2019)
**Subsequent citation**: hiQ Labs, Inc. v. LinkedIn Corp., 31 F.4th 1180 (9th Cir. 2022)
**Related Supreme Court order**: LinkedIn Corp. v. hiQ Labs, Inc., 141 S. Ct. 2752 (2021)
**District Court settlement**: N.D. Cal., Nov. 2022

---

### Background

hiQ Labs was a small data analytics company that scraped public LinkedIn member profiles using
automated bots to build workforce analytics products. LinkedIn, after tolerating this for a period,
sent a cease-and-desist letter in May 2017 and deployed technical countermeasures (IP blocking)
to prevent hiQ's access. LinkedIn invoked:

- The Computer Fraud and Abuse Act (CFAA), 18 U.S.C. § 1030
- The Digital Millennium Copyright Act (DMCA)
- California Penal Code § 502(c) (unauthorized computer access)
- Common law trespass to chattels

hiQ responded by filing suit seeking:
(a) A preliminary injunction requiring LinkedIn to stop blocking hiQ's access
(b) A declaratory judgment that its scraping did not violate those statutes

---

### Procedural History

**2017 — District Court (N.D. Cal.)**
The district court granted hiQ's preliminary injunction. It found:
- hiQ demonstrated likelihood of irreparable harm (its business would cease to exist)
- The balance of hardships favored hiQ
- Public interest favored allowing access to publicly available data

**2019 — Ninth Circuit First Ruling (938 F.3d 985)**
The Ninth Circuit affirmed the preliminary injunction. Key holdings:
- Scraping publicly accessible data does NOT constitute unauthorized access under the CFAA
- The CFAA's prohibition on "without authorization" applies only to data behind authentication
  walls (passwords, login gates); it does not apply to open, publicly viewable information
- LinkedIn's selective blocking of a competitor — while leaving data publicly accessible to
  all other visitors — raised serious concerns about unfair competition and tortious interference
  under California law
- An "information monopoly" over publicly available data would be inconsistent with antitrust
  principles

**June 14, 2021 — Supreme Court vacatur**
LinkedIn petitioned the Supreme Court. The Supreme Court vacated the Ninth Circuit's 2019
decision and remanded for further consideration in light of Van Buren v. United States,
141 S. Ct. 1648 (2021). In Van Buren, the Court had ruled that the CFAA's "exceeds authorized
access" language applies only when a person with authorized access uses it to obtain information
they are not permitted to access — NOT merely accessing publicly available pages. The Supreme
Court explicitly did NOT rule on the merits of the hiQ case.

**April 2022 — Ninth Circuit Second Ruling (31 F.4th 1180)**
On remand, the Ninth Circuit REAFFIRMED its original decision. It held that Van Buren actually
reinforced the prior analysis: under the Van Buren framework, "without authorization" in the CFAA
means without any permission to enter the system at all — scraping public data that any visitor
can see falls outside the CFAA's reach.

**November 2022 — District Court Ruling and Settlement**
Despite winning on the CFAA front, hiQ lost on CONTRACT grounds. The district court found
that hiQ had BREACHED LinkedIn's User Agreement. A settlement was reached:
- $500,000 judgment against hiQ
- Permanent injunction requiring hiQ to cease all LinkedIn scraping
- Destruction of all source code, scraped data, and derived algorithms

---

### Key Takeaways from hiQ

**What survives as precedent:**
- The Ninth Circuit's CFAA ruling is still good law: scraping publicly accessible data
  does NOT violate the Computer Fraud and Abuse Act. This is the foundational pro-scraping
  precedent in the United States as of 2026.
- LinkedIn cannot use the CFAA (a federal criminal statute) to stop scraping of public profiles.
- Selectively blocking competitors from accessing public data may constitute unfair competition
  under California law.
- browse-wrap agreements (terms on a page users passively visit) have weaker enforceability
  over commercial data use than clickwrap (explicit "I agree") agreements.

**What hiQ clarifies about risk:**
- The CFAA defense only helps if the scraper has NOT agreed to LinkedIn's Terms of Service
  (e.g., scraping while logged out, never having created an account).
- If a scraper HAS an account and has agreed to LinkedIn's ToS, breach of contract claims
  survive and LinkedIn WILL pursue them.
- hiQ ultimately lost — despite winning the CFAA argument — because it breached the contract.
- LinkedIn's enforcement is aggressive, backed by Microsoft's legal budget, and results in
  permanent injunctions plus significant monetary judgments.

**Antitrust / broader implications:**
- The Ninth Circuit's unfair competition analysis suggests that platforms cannot create
  "information monopolies" over publicly available data by selectively blocking competitors.
- This may have implications for antitrust law in jurisdictions beyond the US, as similar
  principles exist in EU competition law.

---

### Related Enforcement Actions (Post-hiQ)

| Target     | Year      | Outcome                                               |
|------------|-----------|-------------------------------------------------------|
| hiQ Labs   | 2017–2022 | $500K + permanent injunction + data destruction       |
| Proxycurl  | 2024–2025 | Permanent injunction; company shut down               |
| ProAPIs    | 2025–2026 | Settlement (terms undisclosed); industrial-scale      |
|            |           | fake account creation alleged                         |

Source: JoshAugust/Enrichment repo, research/buildvsbuy/linkedin-extraction.md (2026-03-29)

---

## 2. LINKEDIN TERMS OF SERVICE RESTRICTIONS ON AUTOMATED DATA COLLECTION

### What the ToS Prohibits (LinkedIn User Agreement, currently effective)

LinkedIn's User Agreement (accessible at linkedin.com/legal/user-agreement) explicitly
prohibits the following activities related to automated data collection:

**Section 8.2 — Do's and Don'ts:**

Users MAY NOT:
- Use bots, crawlers, scrapers, or other automated tools to access, copy, or scrape
  the LinkedIn platform or any data on it
- Scrape, crawl, or spider any content from the LinkedIn platform
- Access LinkedIn to collect data or information for use in a competing product or service
- Use manual processes to monitor or copy material on LinkedIn without written consent
- Interfere with or disrupt LinkedIn's services or networks
- Use data mining, robots, or similar data gathering methods
- Reverse-engineer, compile, or decode any data from LinkedIn's systems

**Key contractual provisions:**
- These prohibitions apply to all registered users who have agreed to the User Agreement
- The ToS is a clickwrap agreement — users must actively create an account and accept terms
- LinkedIn's legal team treats ToS breach as the primary enforcement mechanism post-hiQ,
  precisely because CFAA claims are now weaker following the Ninth Circuit decisions

### LinkedIn's Technical Enforcement Mechanisms

LinkedIn deploys multiple layers of technical protection:

**Anti-bot detection:**
- Rate limiting and IP-based throttling
- CAPTCHA challenges for suspicious activity
- Session cookie monitoring (detects "impossible travel" — cookie used from data center
  IP when account is known to be in a different geography)
- Browser fingerprinting and behavioral analysis
- Detection of known automation tool signatures (Selenium, Puppeteer patterns)

**Account-level enforcement:**
- "Unusual activity" warning messages
- Temporary restrictions (connection limits, search throttling)
- Account suspension or restriction
- Permanent account bans

**Legal enforcement escalation:**
- Cease-and-desist letters
- Federal lawsuits (breach of contract, state law claims, DMCA where applicable)
- Permanent injunctions requiring cessation and data destruction
- Monetary judgments ($500K+ in hiQ, undisclosed in Proxycurl and ProAPIs)

### The Proxycurl Precedent (2024–2025)

LinkedIn sued Proxycurl (a developer-friendly API that resold scraped LinkedIn profile data)
in January 2024. The court entered a permanent injunction. Proxycurl shut down entirely in
early 2025, citing LinkedIn's (via Microsoft) "unlimited war chest." This demonstrates that
LinkedIn will target not just scrapers but the TOOLS that enable scraping.

Source: JoshAugust/Enrichment, linkedin-extraction.md (2026-03-29)

---

## 3. GDPR AND CCPA IMPLICATIONS FOR SCRAPING LINKEDIN PROFILES

### GDPR (General Data Protection Regulation) — EU/EEA

**Applicability:**
GDPR applies to ANY processing of personal data of EU/EEA individuals, regardless of where
the processing entity is located. A US company scraping European LinkedIn profiles is fully
subject to GDPR.

**What counts as "personal data" in the LinkedIn scraping context:**
Under GDPR Article 4(1), personal data is any information relating to an identified or
identifiable natural person. For LinkedIn profiles, ALL of the following are personal data:
- Name, email address, phone number
- Job title and employer
- Profile photo (biometric data — special category requiring explicit consent)
- Work history, education, skills
- Location data
- Connections and social graph
- Inferred characteristics (salary range, seniority level)

**Lawful Basis Required (GDPR Article 6):**
Three bases are potentially relevant for B2B LinkedIn scraping:

1. CONSENT (Art. 6(1)(a)): Impractical for scraping — you cannot obtain consent from
   individuals before collecting their data.

2. LEGITIMATE INTEREST (Art. 6(1)(f)): The most common basis for commercial B2B scraping.
   Requires documentation of a Legitimate Interest Assessment (LIA) balancing your business
   interest against the data subject's rights. B2B professional data (name, job title,
   business email from a public profile) is generally viewed more favorably here because:
   - The data subject published it in a professional context
   - Business communication is a reasonable expectation
   - Impact on individuals is lower (vs. consumer profiling)

3. PUBLIC INTEREST (Art. 6(1)(e)): Available primarily to public authorities and academic
   researchers, NOT commercial scrapers.

**Key GDPR compliance obligations for LinkedIn scrapers:**
- Conduct and document a Legitimate Interest Assessment BEFORE scraping begins
- Provide privacy notice to data subjects within 1 month of collection (Art. 14)
- Implement data minimization (collect only what is necessary for the stated purpose)
- Establish processes to honor data subject rights: access (Art. 15), erasure/right to
  be forgotten (Art. 17), objection (Art. 21)
- Maintain Records of Processing Activities (ROPA)
- For large-scale scraping: conduct a Data Protection Impact Assessment (DPIA, Art. 35)
- Implement appropriate security measures for stored data
- CRITICAL: "Publicly available" does NOT exempt data from GDPR obligations. A public
  LinkedIn profile is still personal data requiring a lawful basis to process.

**Special category data warning:**
Profile photos are biometric data (Art. 9 special category). Scraping profile photos
likely requires EXPLICIT CONSENT, not just legitimate interest. This is extremely
difficult to obtain at scale and represents high regulatory risk.

**Clearview AI enforcement precedent:**
- Italy GDPR fine: €20M (2022) — scraping facial images without consent
- France GDPR fine: €20M (2022) — same
- UK GDPR fine: £7.5M (2022) — same
These fines were specifically for scraping publicly accessible photos without lawful basis.

**GDPR enforcement trend:**
By 2026, regulators treat scraping of personal data as a priority enforcement area.
An unnamed Irish data broker received a €1.2M fine in 2023 for scraping personal data
without lawful basis. A Spanish marketing firm was fined €500K in 2024 for an insufficient
legitimate interest assessment.

Source: rdoyle99/ai-search-sites, gdpr-ccpa-web-scraping.astro (dated Jan 24, 2026)

---

### CCPA/CPRA (California Consumer Privacy Act / California Privacy Rights Act)

**Applicability threshold:**
Applies to businesses that collect personal information of California residents AND meet
at least one of:
- Annual revenue over $25M
- Data on 100,000+ consumers
- 50%+ revenue from selling personal data

**Key differences from GDPR for scrapers:**
- CCPA does NOT require a lawful basis for initial data collection (unlike GDPR)
- BUT it imposes significant transparency and consumer rights obligations
- "Sale" of personal information is defined broadly: sharing for monetary or other valuable
  consideration (includes sharing scraped data with clients or using commercially)
- If scraping constitutes a "sale," must offer "Do Not Sell My Personal Information" option

**CCPA rights applicable to scraped LinkedIn data:**
- Right to know what data was collected (§1798.100)
- Right to deletion (§1798.105)
- Right to opt out of sale (§1798.120)
- Right to non-discrimination for exercising rights (§1798.125)

**CCPA penalties:**
- $2,500 per unintentional violation
- $7,500 per intentional violation
- These are per-record amounts — at LinkedIn scraping scale (millions of profiles),
  potential liability is enormous
- 2025 enforcement example: Marketing firm fined $1.5M for failure to honor opt-out
  requests for scraped data

**CCPA vs. GDPR comparison for LinkedIn scraping:**

| Factor                 | GDPR                      | CCPA/CPRA                   |
|------------------------|---------------------------|-----------------------------|
| Lawful basis needed    | Yes (6 bases)             | No                          |
| Transparency notice    | Required (within 1 month) | "At or before collection"   |
| Right to delete        | Yes (Art. 17)             | Yes (§1798.105)             |
| Opt-out of sale        | N/A                       | Yes (§1798.120)             |
| Data minimization      | Explicit requirement      | Proportionality (CPRA)      |
| Max penalties          | €20M or 4% global revenue | $7,500/intentional violation|
| Applies to public data | Yes                       | Yes                         |

---

### Other Relevant Privacy Regulations

| Law      | Jurisdiction   | Key impact on LinkedIn scraping                  |
|----------|----------------|--------------------------------------------------|
| LGPD     | Brazil         | Similar to GDPR; lawful basis required           |
| PIPEDA   | Canada         | Consent required; proportionality test           |
| DPDP Act | India          | Notice and consent; data fiduciary obligations   |
| UK GDPR  | United Kingdom | Post-Brexit equivalent to EU GDPR                |
| State US | VA, CO, CT,    | Opt-out rights; varying requirements by state    |
|          | UT, TX, etc.   |                                                  |

Global trend: By 2026, 140+ countries have comprehensive privacy legislation. Cross-border
LinkedIn scraping triggers multiple overlapping compliance frameworks simultaneously.

---

## 4. WHAT DATA IS "PUBLIC" ON LINKEDIN AND WHAT COURTS HAVE SAID

### LinkedIn's Public vs. Private Profile Architecture

LinkedIn has tiered visibility settings controlled by users:

**Tier 1 — Fully Public (visible to anyone, no login required):**
- Name, headline, current company, location
- Profile photo (thumbnail)
- Summary/About section (first portion)
- Public URL (linkedin.com/in/username)
These are indexed by Google and accessible via direct URL without authentication.

**Tier 2 — LinkedIn-visible (requires login, accessible to all members):**
- Full work history with dates
- Full education details
- Skills and endorsements
- Certifications
- Recommendations
- "People Also Viewed" suggestions
- Connections count

**Tier 3 — Connection-gated (only accessible to 1st or 2nd degree connections):**
- Email address (unless user makes it public)
- Phone number
- Full contact information
- Some "open to work" details

**Tier 4 — Private (never exposed):**
- Direct messages
- Job applications
- Hidden connection details
- Private activity (e.g., who viewed your profile, private bookmarks)

### What Courts Have Said About Scraping Public Data

**The core legal principle established by hiQ:**
The Ninth Circuit in 938 F.3d 985 (2019) and reaffirmed in 31 F.4th 1180 (2022) held that:
"Scraping of publicly accessible data does not constitute 'unauthorized access' under the CFAA."

The court reasoned that data which anyone can view — without any login, password, or
authentication step — is not "protected" within the meaning of the CFAA's prohibition on
"accessing a computer without authorization." To hold otherwise would give website operators
the power to unilaterally exclude specific parties from accessing information freely available
to the general public, which the court found concerning under both the text of the CFAA and
principles of antitrust/unfair competition law.

**Craigslist v. 3Taps (N.D. Cal. 2013) — the critical counterpoint:**
3Taps scraped Craigslist listings (public data) but CONTINUED SCRAPING AFTER receiving
an explicit cease-and-desist letter and being blocked. The court found this DID constitute
unauthorized access under CFAA. The distinction: after receiving explicit notice of prohibition
plus continued scraping with circumvention = CFAA violation. First-time public data access
without prior notice = not a CFAA violation.

**Meta v. Bright Data (N.D. Cal., 2024):**
Meta sued Bright Data for scraping public Facebook/Instagram data. Court DISMISSED. Key holding:
Bright Data scraped while LOGGED OUT of the platforms. Since LinkedIn's and Meta's ToS only
bind users who are logged in and using the service, logged-out scraping of public data was
not bound by those terms. Court ruled Bright Data did not violate Meta's ToS.
Implication: logged-out scraping of public LinkedIn data may be outside ToS scope.

**X (Twitter) v. Bright Data (N.D. Cal., 2024):**
Court DISMISSED X's claims against Bright Data. Key findings:
- Server capacity diminishment alone is insufficient injury for trespass claim
- IP rotation is NOT deceptive — no obligation to identify yourself by specific IP
- X's breach of contract claim for public data scraping was preempted by federal copyright
  law (because users, not X, own the content)
- X cannot unilaterally change contract terms mid-litigation

**Ziff Davis v. OpenAI (S.D.N.Y., December 2025):**
Judge Sidney Stein ruled that robots.txt files do NOT "effectively control access" under
DMCA Section 1201. Robots.txt is like a "keep off the grass" sign — a passive advisory,
not a technological protection measure. This means bypassing robots.txt instructions
cannot be DMCA circumvention.

**The emerging DMCA Section 1201 threat (Google v. SerpApi, filed Dec 2025):**
Google chose to sue SerpApi under DMCA Section 1201 (not CFAA), arguing that Google's
"SearchGuard" anti-bot system is a "technological protection measure" and that SerpApi's
IP rotation, fake browsers, and token syndication constitute illegal circumvention. The
unresolved question as of mid-2026: does an active anti-bot system (CAPTCHA, behavioral
analysis, JavaScript challenges) constitute an "access control" under DMCA 1201?
If courts say YES, any website with copyrighted content AND bot detection gets federal
anti-circumvention law as a weapon against scrapers. This would dramatically shift the
legal landscape. Hearing on motion to dismiss: May 19, 2026. Status: UNRESOLVED.

### Summary: What the Law Currently Permits vs. Prohibits

**Generally PERMITTED (as of 2026):**
- Scraping Tier 1 public data (accessible without login) without prior C&D notice
- Accessing public LinkedIn profiles through Google's index (no LinkedIn ToS applies)
- Logged-out scraping of public pages (per Meta v. Bright Data logic)
- Using IP rotation without deception (per X v. Bright Data)

**Generally PROHIBITED or HIGH RISK:**
- Scraping after receiving a cease-and-desist letter (Craigslist v. 3Taps)
- Scraping while logged in with a LinkedIn account (ToS breach)
- Scraping login-gated (Tier 2+) data (CFAA + ToS breach)
- Scraping profile photos at scale (GDPR biometric data risk)
- Circumventing active anti-bot systems (unresolved DMCA 1201 risk)
- Scraping personal data of EU residents without lawful basis (GDPR)

---

## 5. ETHICAL SCRAPING IN THE LINKEDIN CONTEXT

"Ethical scraping" is not a legal term but a framework of practices that go beyond minimum
legal compliance to respect user autonomy, platform integrity, and privacy as a fundamental
right. In the LinkedIn context, ethical scraping involves five intersecting considerations:

### 5.1 User Consent and Transparency

**The core tension:**
LinkedIn users choose to make certain information public to expand their professional network.
However, they typically did not consent to that information being collected in bulk by third
parties for commercial data products, algorithmic profiling, or purposes unrelated to
professional networking.

**What "ethical" looks like:**
- Scrape only data users have intentionally made public (Tier 1 profiles) and only for
  purposes reasonably consistent with why they made it public (professional networking,
  research, business development)
- Do NOT scrape to build surveillance databases, behavioral profiles, or targeting lists
  for purposes users would object to if informed
- Provide transparency mechanisms: if you are building a product using scraped LinkedIn data,
  disclose this and offer data subjects a way to opt out or request deletion
- Under GDPR Art. 14, inform data subjects about your processing within 1 month — this is
  a legal requirement that also serves as an ethical transparency mechanism

**The "contextual integrity" principle:**
Privacy theorist Helen Nissenbaum's concept: information flows appropriately when they
match the norms of the context in which they were shared. A user sharing their job title
on LinkedIn expects it to be visible to professional contacts — not necessarily to be
scraped into a database sold to marketers or used for automated outreach at scale.
Ethical scraping considers whether the use case respects the contextual norms under which
the data was shared.

### 5.2 Robots.txt — Status and Ethical Obligation

**Legal status (confirmed by courts):**
robots.txt is NOT legally binding. As confirmed in Ziff Davis v. OpenAI (S.D.N.Y., Dec 2025)
and accepted in the broader scraping legal community, robots.txt is a voluntary advisory
protocol. Violating it is not a CFAA violation, not a DMCA circumvention, and not a breach
of contract on its own.

**LinkedIn's robots.txt:**
LinkedIn's robots.txt (accessible at linkedin.com/robots.txt) disallows scraping by all
user-agents except explicitly whitelisted ones (primarily Google, Bing). It does NOT
legally prevent scraping but signals LinkedIn's explicit preferences.

**The ethical position:**
Despite its non-legal status, ethical scraping frameworks treat robots.txt compliance
as a best practice because:
- It represents the site operator's explicitly stated preferences
- Respecting it reduces server load and infrastructure costs for the platform
- It signals good faith in any subsequent legal dispute
- It is a foundational norm of the web community (RFC 9309, the formal robots.txt standard)

**Best practice**: Respect robots.txt as a signal of the site operator's preferences
even when not legally required, UNLESS there is a strong public interest justification
for not doing so (e.g., academic research, journalism, public interest analysis).

### 5.3 Data Minimization

**Legal basis:**
GDPR Article 5(1)(c) mandates data minimization as a core principle: "Personal data shall
be adequate, relevant and limited to what is necessary in relation to the purposes for which
they are processed." CCPA/CPRA incorporates a proportionality requirement.

**Ethical application to LinkedIn scraping:**
- Collect only the specific fields necessary for your stated purpose
- If you need names and job titles for B2B outreach, do not also collect profile photos,
  personal interests, group memberships, and connection graphs
- Delete data when it is no longer needed for the purpose for which it was collected
- Do not build data lakes "in case they're useful later" — this violates minimization principles

**Practical data minimization checklist for LinkedIn scraping:**
- Define the specific purpose BEFORE scraping
- Map which fields are necessary for that purpose (and which are merely convenient)
- Configure scrapers to collect only necessary fields
- Set retention periods and enforce deletion
- Document your minimization decisions for compliance audit purposes

**Fields generally appropriate for B2B professional outreach:**
Name, job title, company, location, industry, professional headline

**Fields requiring strong justification:**
Full work history dates, education history, skills lists, certifications, language proficiencies

**Fields to avoid entirely at scale:**
Profile photos, personal interests, group memberships, social connections graph,
inferred characteristics (salary, seniority), recommendations text

### 5.4 Rate Limiting, Infrastructure Respect, and Non-Disruption

**Legal context:**
The trespass to chattels doctrine (used in Craigslist v. 3Taps and similar cases) requires
actual harm to the server/system to establish liability. Courts have said server capacity
diminishment alone (X v. Bright Data) is insufficient, but excessive scraping that
demonstrably degrades performance can support a claim.

**Ethical practice:**
- Implement meaningful delays between requests (randomized, not fixed-interval, to avoid
  detection patterns — but delays should be genuine, not just to evade detection)
- Identify your scraper with an honest User-Agent string including contact information
- Scrape at off-peak hours (night-time in the target platform's timezone)
- Implement exponential backoff when encountering rate limit responses (429 status codes)
- Do not use techniques whose sole purpose is deception (fake browser impersonation,
  credential stuffing, CAPTCHA solving services for bypassing security)

**Safe operating parameters for LinkedIn (from practitioner consensus):**
- Maximum ~80 profile views per day per account before ban risk increases
- Maximum ~25–40 connection requests per week
- Use residential IPs in your actual location (not data center IPs)
- Randomize delays; do not use millisecond-precision automation

### 5.5 Purpose Legitimacy and Non-Harmful Use

**The ethical test:**
Even if scraping is technically legal and technically compliant with privacy law, the
use case matters. Ethical scraping considers the potential harm from the end application.

**Generally considered legitimate purposes:**
- B2B sales prospecting and professional outreach (proportionate to data collected)
- Academic research (with IRB approval for human subjects research)
- Journalism and public interest investigation
- Compliance and background check use cases (with appropriate legal authority)
- Recruitment and talent sourcing (LinkedIn's own core use case)

**Ethically questionable or prohibited purposes:**
- Building surveillance or tracking systems for individuals
- Profiling individuals for political targeting, manipulation, or discrimination
- Constructing databases for stalking, harassment, or identification of activists
- Training AI models on scraped personal data without consent or lawful basis
- Reselling scraped personal data without adequate privacy protections for subjects

**Institutional review standard:**
Academic research using scraped LinkedIn data typically requires Institutional Review
Board (IRB) approval under 45 C.F.R. Part 46 (Common Rule). IRB standards require:
- Minimization of privacy risk to data subjects
- Ensuring data is de-identified where possible
- Justification that the research value outweighs the privacy intrusion

---

## 6. SUMMARY RISK MATRIX

| Activity                              | CFAA risk   | ToS risk  | GDPR risk    | CCPA risk   | Ethical assessment      |
|---------------------------------------|-------------|-----------|--------------|-------------|-------------------------|
| Scraping public profiles, no account  | Low (hiQ)   | Low       | Medium       | Medium      | Borderline              |
| Scraping public profiles, logged in   | Low (hiQ)   | HIGH      | Medium       | Medium      | Generally problematic   |
| Scraping logged-in (Tier 2+) data     | HIGH (CFAA) | HIGH      | HIGH         | HIGH        | Prohibited              |
| Continuing after C&D letter           | HIGH (3Taps)| HIGH      | HIGH         | HIGH        | Prohibited              |
| Scraping profile photos at scale      | Low         | HIGH      | VERY HIGH    | Medium      | Ethically problematic   |
| Google-dork-indexed public profiles   | Low         | Low       | Medium       | Medium      | Borderline permissible  |
| Using official LinkedIn API           | None        | None      | Compliant    | Compliant   | Fully ethical           |
| Using 3rd-party data vendor (Apollo)  | None        | None      | Vendor risk  | Vendor risk | Ethical (due diligence) |
| Scraping for AI training without basis| Low         | HIGH      | VERY HIGH    | HIGH        | Ethically prohibited    |

---

## 7. SOURCES AND LEGAL CITATIONS

### Primary Legal Citations

| Citation                                                          | Date            | Significance                                |
|-------------------------------------------------------------------|-----------------|---------------------------------------------|
| hiQ Labs, Inc. v. LinkedIn Corp., 938 F.3d 985 (9th Cir. 2019)   | Sept 2019       | Scraping public data not CFAA violation     |
| LinkedIn Corp. v. hiQ Labs, Inc., 141 S. Ct. 2752 (2021)         | June 14, 2021   | SCOTUS vacates 9th Cir., remands under      |
|                                                                   |                 | Van Buren                                   |
| Van Buren v. United States, 141 S. Ct. 1648 (2021)               | June 3, 2021    | CFAA "exceeds authorized access" narrowed   |
| hiQ Labs, Inc. v. LinkedIn Corp., 31 F.4th 1180 (9th Cir. 2022)  | April 2022      | 9th Cir. reaffirms on remand                |
| hiQ settlement, N.D. Cal.                                         | November 2022   | $500K, permanent injunction, data destroy   |
| Craigslist Inc. v. 3Taps Inc., 964 F. Supp. 2d 1178 (N.D. Cal.   | 2013            | Post-C&D scraping = CFAA violation          |
| 2013)                                                             |                 |                                             |
| Meta Platforms v. Bright Data Ltd., N.D. Cal.                     | 2024            | Logged-out scraping not bound by ToS        |
| X Corp. v. Bright Data Ltd., N.D. Cal.                           | 2024            | IP rotation not deceptive; ToS claims       |
|                                                                   |                 | preempted by copyright for user content     |
| Google LLC v. SerpApi, N.D. Cal. No. 25-10826                     | Filed Dec 2025  | DMCA Sec. 1201 anti-bot theory; UNRESOLVED  |
| Ziff Davis v. OpenAI, S.D.N.Y.                                   | December 2025   | robots.txt not "access control" under DMCA  |

### Regulatory Citations

| Citation                                             | Jurisdiction   | Key provision for scrapers                         |
|------------------------------------------------------|----------------|----------------------------------------------------|
| GDPR (Regulation (EU) 2016/679), Arts. 4, 5, 6,    | EU/EEA         | Personal data definition; lawful basis;            |
| 9, 13, 14, 15, 17, 21, 35                           |                | minimization; data subject rights; DPIA            |
| California Consumer Privacy Act, Cal. Civ. Code     | California     | Consumer rights; opt-out of sale; penalties        |
| §§ 1798.100–1798.199                                |                |                                                    |
| California Privacy Rights Act (CPRA), 2020          | California     | Amends CCPA; adds proportionality; CPPA            |
|                                                     |                | enforcement authority                              |
| Computer Fraud and Abuse Act, 18 U.S.C. § 1030      | Federal US     | Unauthorized computer access; post-hiQ weak        |
|                                                     |                | tool against public data scraping                  |
| DMCA Section 1201, 17 U.S.C. § 1201                | Federal US     | Anti-circumvention; emerging risk for scrapers     |
|                                                     |                | who bypass active bot detection                    |
| EDPB Guidelines on Data Scraping (2022)             | EU/EEA         | Social media scraping requires lawful basis;       |
|                                                     |                | "public" data still personal data                  |

### Enforcement Precedents on Privacy Violations

| Year | Entity          | Law          | Fine       | Violation                               |
|------|-----------------|--------------|------------|-----------------------------------------|
| 2022 | Clearview AI    | GDPR Italy   | €20M       | Scraping facial images without consent  |
| 2022 | Clearview AI    | GDPR France  | €20M       | Scraping facial images without consent  |
| 2022 | Clearview AI    | UK GDPR      | £7.5M      | Scraping facial images without consent  |
| 2023 | Unnamed broker  | GDPR Ireland | €1.2M      | Scraping without lawful basis           |
| 2024 | Marketing firm  | GDPR Spain   | €500K      | Insufficient LIA for scraped data       |
| 2025 | Marketing firm  | CCPA         | $1.5M      | Failure to honor opt-out for scraped    |
|      |                 |              |            | data                                    |

### GitHub Source Documents Used in This Research

| Document                                                          | Repository                                  | Date Updated |
|-------------------------------------------------------------------|---------------------------------------------|--------------|
| HiQ_Labs_v__LinkedIn.txt                                         | usamaahmedsh/synthetic-data-langchain-rag   | 2025         |
| concepts/web-scraping-legal-landscape.md                         | TheWebScrapingClub/scraping-wiki            | 2026-05-07   |
| research/buildvsbuy/linkedin-extraction.md                       | JoshAugust/Enrichment                       | 2026-03-29   |
| Social-Media-Scraping/.../ETHICAL_GUIDELINES.md                  | Humanitariansai/Madison                     | 2025-10-27   |
| iswebscrapinglegal.com/...gdpr-ccpa-web-scraping.astro           | rdoyle99/ai-search-sites                    | 2026-01-24   |

### Key Reference URLs

- hiQ Labs v. LinkedIn (Justia): https://law.justia.com/cases/federal/appellate-courts/ca9/17-16783/17-16783-2019-09-09.html
- Van Buren v. United States (SCOTUS): https://www.supremecourt.gov/opinions/20pdf/19-783_k53l.pdf
- LinkedIn User Agreement: https://www.linkedin.com/legal/user-agreement
- LinkedIn Privacy Policy: https://www.linkedin.com/legal/privacy-policy
- LinkedIn robots.txt: https://www.linkedin.com/robots.txt
- GDPR full text: https://gdpr-info.eu/
- CCPA/CPRA: https://oag.ca.gov/privacy/ccpa
- EDPB Guidelines on scraping social media (2022): https://edpb.europa.eu/system/files/2022-06/edpb_guidelines_202203_scraped_data_en.pdf
- TheWebScrapingClub legal landscape wiki: https://github.com/TheWebScrapingClub/scraping-wiki
- EFF statement on scraping: https://www.eff.org/deeplinks/2022/04/scraping-public-websites-still-not-crime-hiq-v-linkedin-decision

---

*Report compiled: June 4, 2026*
*Sources: GitHub code search, case law, regulatory texts, practitioner documentation*
*This document is for informational and research purposes only and does not constitute legal advice.*
*Consult a qualified attorney for legal guidance specific to your situation.*
