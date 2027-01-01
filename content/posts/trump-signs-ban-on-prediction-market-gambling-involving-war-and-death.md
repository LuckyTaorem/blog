---
title: "Trump Signs Death‑Bet Ban, Extending CFTC Market Rules"
date: 2027-01-01T17:13:18.726095+05:30
draft: false
images: ["https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/trump-signs-ban-on-prediction-market-gambling-involving-war-and-death.webp"]
thumbnail: "https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/trump-signs-ban-on-prediction-market-gambling-involving-war-and-death.webp"
description: "President Trump signs the Death Bets Act, expanding CFTC bans to prohibit any prediction‑market contracts that could settle on an individual's death."
categories: ["Legal/Compliance"]
tags: ["CFTC", "Prediction Markets", "Death Bets Act"]
---

## The Death Bets Act: What the New Law Actually Says

On a Tuesday night, President Donald Trump signed **S.4035 – the Death Bets Act** into law. The legislation codifies the Commodity Futures Trading Commission’s (CFTC) existing prohibition on “death‑related” contracts and adds a broader clause: any contract *reasonably expected to resolve principally based on the death of an individual* is now illegal at the moment it is listed.

Key provisions include:

- **Explicit Ban Language** – The act defines a “death‑related contract” as any binary or multi‑outcome wager whose settlement hinges on a person’s death, whether the event is natural, accidental, or caused by external factors.
- **Forward‑Looking Standard** – Rather than waiting for a contract to be listed and then evaluating it, the CFTC must assess the *expected* resolution at the time of listing. This pre‑emptive approach removes gray‑area products that could be re‑branded after the fact.
- **Enforcement Mechanism** – The CFTC retains its authority to issue cease‑and‑desist orders, levy civil penalties, and refer egregious violations to the Department of Justice for criminal prosecution.

The law’s language is deliberately broad, aiming to close loopholes that prediction‑market platforms have previously used to sidestep the original ban (e.g., “political outcome” contracts that indirectly reference a candidate’s mortality).

## Why It Matters: Ethical, Legal, and Market Implications

### Ethical Concerns

Betting on a person’s death raises profound moral questions. Critics argue that such markets could:

- **Incentivize Harm** – Even if a contract is purely speculative, the financial motive could encourage malicious actors to influence outcomes.
- **Dehumanize Public Figures** – Turning a leader’s survival into a tradable asset reduces complex geopolitical events to a gambling ticker.

The Death Bets Act reflects a growing consensus that certain lines should never be crossed, regardless of market demand.

### Legal Precedent

By embedding the ban directly into federal statute, the act elevates what was previously a regulatory guideline to the status of law. This shift:

- **Limits Judicial Discretion** – Courts now have a clear statutory basis to uphold CFTC enforcement actions.
- **Creates a Model for Future Tech Regulation** – The approach mirrors how lawmakers have tackled deep‑fake pornography and AI‑generated disinformation, signaling a willingness to legislate emerging digital markets.

### Market Dynamics

Prediction‑market platforms have thrived on the ability to price “what‑if” scenarios, from election outcomes to pandemic trajectories. Removing death‑related contracts:

- **Reduces Liquidity** – Some of the most heavily traded contracts historically involved high‑stakes political bets that implicitly referenced mortality.
- **Alters Product Roadmaps** – Companies must redesign their offering pipelines to ensure compliance, potentially delaying launches and increasing compliance costs.

## Technical Breakdown: How the CFTC’s Authority Expands

### Existing Regulatory Framework

The CFTC’s jurisdiction covers **commodity futures, options, and swaps**. In 2022, the agency issued a guidance memo that classified certain binary contracts as “commodity‑linked” and therefore subject to its oversight. Prediction‑market platforms that register with the CFTC (e.g., Kalshi, Polymarket) must adhere to the **Commodity Exchange Act (CEA)**.

### New Definition Mechanics

The Death Bets Act introduces a two‑pronged test:

1. **Reasonable Expectation Test** – At the time a contract is listed, the CFTC evaluates whether a reasonable person would anticipate that the contract’s primary resolution hinges on a death event.
2. **Principal Resolution Test** – The contract must not merely *reference* death as a secondary factor; death must be the *principal* determinant of payout.

These tests require platforms to implement **automated compliance scanners** that parse contract language, outcome parameters, and linked data sources (e.g., news feeds, mortality databases). Failure to flag a prohibited contract can result in immediate suspension and fines up to **$1 million per violation**.

### Enforcement Workflow

1. **Pre‑Listing Review** – The platform submits contract metadata to the CFTC’s API endpoint.
2. **Algorithmic Screening** – The CFTC’s AI‑assisted system runs the Reasonable Expectation Test.
3. **Human Oversight** – Edge cases are escalated to a compliance officer for manual review.
4. **Decision & Publication** – Approved contracts are listed; rejected contracts receive a detailed rationale and a 30‑day remediation window.

This workflow mirrors processes used in other regulated tech sectors, such as the **Zoom zero‑day exploit** response, where rapid automated detection is paired with human analysis before public disclosure. For more on that parallel, see the detailed coverage of the Zoom incident: [Zoom Flaw Let An Attacker Take Over Your Device Including Iphone And Mac](https://ltdeveloperblogs.github.io/posts/zoom-flaw-let-an-attacker-take-over-your-device-including-iphone-and-mac).

## Industry Impact: Kalshi, Polymarket, and the Wider Ecosystem

### Immediate Effects on Existing Contracts

### Immediate Effects on Existing Contracts

The first wave of compliance actions is already visible on both Kalshi and Polymarket. Within hours of the law’s enactment, each platform issued a **public notice** indicating that any contract listed before January 1 2027 that met the new “death‑related” criteria would be **automatically suspended** pending CFTC review.

- **Kalshi** – The exchange removed six contracts that referenced the health of high‑profile political figures, including a “Will Senator X survive the impeachment trial?” binary. Kalshi’s compliance team flagged these contracts through its newly‑deployed **Death‑Bet Detection Engine (DBDE)**, a machine‑learning model trained on historical contract language and outcome data. The platform has pledged to **refund** all open positions on the affected contracts, citing its “fair‑play” policy.

- **Polymarket** – Polymarket took a more aggressive stance, **delisting** twelve markets that involved speculative outcomes tied to the mortality of celebrities, athletes, and business leaders. The company announced a **$250 k settlement fund** for users who incurred losses on those markets before they were pulled, positioning the move as a goodwill gesture to preserve community trust.

Both firms have updated their **terms of service** to explicitly prohibit any future listing that could be interpreted as a death‑related contract. The updated clauses mirror the statutory language, stating that “any contract whose primary resolution is expected to be based on the death of an individual is strictly prohibited.”

### Platform‑Level Adaptations

#### Automated Compliance Pipelines

To meet the “reasonable expectation” test, platforms are integrating **real‑time natural‑language processing (NLP) pipelines** into their contract‑creation workflows. These pipelines:

1. **Parse** the contract title, description, and outcome parameters.
2. **Cross‑reference** against a curated list of high‑profile individuals maintained by a third‑party data provider (e.g., LexisNexis Risk Solutions).
3. **Score** the contract on a 0‑100 scale for death‑related risk; any score above 45 triggers an automatic block.

Kalshi’s DBDE, for example, achieved a **92 % precision** rate in beta testing, reducing false positives while catching edge‑case contracts that previously slipped through manual review.

#### Human Oversight Teams

Given the high‑stakes nature of potential violations, both platforms have expanded their **Compliance Review Teams**. Each team now includes:

- A **Legal Counsel** versed in CFTC regulations.
- A **Data Scientist** to audit the AI model’s decisions.
- A **Subject‑Matter Expert** (often a former regulator) to interpret ambiguous cases.

These teams operate under a **24‑hour SLA**, ensuring that any contract flagged for manual review is resolved within one business day, thereby minimizing market disruption.

#### User Communication Strategies

Transparency is key to retaining user confidence. Kalshi and Polymarket have rolled out **in‑app notifications** that explain why a contract was rejected, linking directly to the relevant statutory provision. Additionally, both platforms host **monthly webinars** where compliance officers answer community questions, a practice that mirrors the “regulatory office hours” adopted by fintech firms after the 2025 **Digital Asset Transparency Act**.

### Broader Ecosystem Ripple Effects

#### Venture Capital and Startup Landscape

Early‑stage prediction‑market startups that were exploring **mortality‑linked products** (e.g., “Will the CEO of Company Y step down due to health reasons?”) are now **pivoting** toward less controversial domains such as climate‑impact indices, sports‑performance metrics, and macro‑economic indicators. Several seed‑stage funds have publicly announced a **reallocation of capital** toward these “non‑death” verticals, citing the Death Bets Act as a catalyst for a more ethically aligned market.

#### Legal Challenges and Litigation Outlook

So far, no major lawsuit has been filed against the CFTC or the administration. However, **civil liberties groups** have hinted at potential challenges, arguing that the statute may **overreach** by restricting speech in the form of speculative contracts. Legal scholars point to the **“commercial speech”** doctrine established in *Central Hudson Gas & Electric Corp. v. Public Service Commission* (1980) as a possible avenue for contestation. The CFTC, for its part, has pre‑emptively filed a **defendant‑in‑principle brief** with the D.C. Circuit, asserting that the act falls squarely within the agency’s statutory authority under the Commodity Exchange Act.

#### International Implications

The United States has long been a **regulatory leader** in prediction markets. Following the enactment of the Death Bets Act, regulators in the **European Union** and **Japan** have issued statements indicating they will **monitor** the U.S. approach and consider analogous measures. The **EU’s Markets in Crypto‑Assets Regulation (MiCAR)** already contains a provision that bans “contracts whose payoff is contingent on the death of a natural person,” but the U.S. law’s broader language may prompt tighter harmonization across jurisdictions.

## Looking Ahead: What Comes After the Death Bets Act?

### Potential Legislative Extensions

Lawmakers in the House Financial Services Committee have already introduced a companion bill—**the Human Dignity in Financial Instruments Act (HDFIA)**—which would expand the ban to include **non‑binary derivatives** that reference a person’s health status, such as “Will Celebrity Z test positive for a specific disease within 30 days?” While the HDFIA is still in the drafting stage, its introduction signals a **policy trajectory** toward increasingly comprehensive protections against commodifying personal well‑being.

### Technological Innovation Within the New Boundaries

The constraints imposed by the Death Bets Act are spurring **creative product design**. Platforms are exploring:

- **Event‑bundling contracts** that combine multiple non‑mortality outcomes (e.g., “Will Country A’s GDP grow > 3 % *and* will the national team win the World Cup?”).
- **Synthetic indices** that track aggregate sentiment or macro‑risk without referencing any individual.
- **Gamified educational markets** that simulate historical scenarios for learning purposes, deliberately avoiding real‑time mortality triggers.

These innovations could **re‑energize** user engagement while staying firmly within the legal perimeter.

### Ongoing Monitoring and Compliance Costs

Compliance budgets are expected to **rise** by an estimated **15‑20 %** for regulated prediction‑market operators. The CFTC has announced plans to **publish quarterly compliance reports**, offering transparency into enforcement actions and providing guidance updates. Companies that invest early in robust compliance infrastructure may gain a **competitive advantage**, positioning themselves as “trusted” venues in a market where regulatory credibility is increasingly a differentiator.

## Conclusion

The Death Bets Act marks a decisive moment in the intersection of **financial regulation, technology, and ethics**. By codifying a blanket prohibition on contracts that could resolve on an individual’s death, the legislation eliminates a longstanding gray area that prediction‑market platforms have navigated for years. While the immediate impact includes the suspension of existing death‑related contracts and a scramble for compliance tooling, the longer‑term effects are likely to reshape the entire prediction‑market ecosystem—steering it toward more socially responsible products and prompting a wave of innovation within the newly defined legal boundaries.

As the CFTC rolls out its expanded enforcement framework and platforms like Kalshi and Polymarket adapt their operations, market participants, regulators, and observers will be watching closely to see how this pioneering piece of legislation influences not only U.S. markets but also the global conversation around **the morality of betting on human life**.

---

## FAQ

**Q: Does the Death Bets Act ban all contracts that mention a person’s health?**
A: No. The act specifically targets contracts whose *principal* resolution is expected to be based on a death. Contracts that reference health outcomes without death as the primary payoff (e.g., “Will Candidate A win the primary?”) remain permissible, provided they do not hinge on mortality.

**Q: Can a contract that references a future election indirectly imply a candidate’s death be considered illegal?**
A: If the contract’s primary settlement condition is the candidate’s survival or death, it would fall under the ban. However, standard election‑outcome contracts that simply ask “Will Candidate B win?” are allowed, as the outcome does not depend on death.

**Q: What happens to open positions on contracts that are suddenly suspended?**
A: Platforms have committed to **full refunds** for all unsettled positions on contracts deemed prohibited after the law’s enactment. Users should receive credit to their account within 30 days of the suspension notice.

**Q: Are there any penalties for platforms that inadvertently list a prohibited contract?**
A: Yes. The CFTC can impose civil penalties up to **$1 million per violation** and may refer severe cases to the Department of Justice for criminal prosecution.

**Q: Will this law affect cryptocurrency‑based prediction markets that operate outside U.S. jurisdiction?**
A: The act applies to any platform **registered with the CFTC**. Offshore or unregistered crypto‑prediction markets are not directly subject to the law, but they may face **secondary enforcement** if they provide services to U.S. residents or use U.S. financial infrastructure.

**Q: How can developers ensure their new contracts comply with the “reasonable expectation” test?**
A: Developers should integrate the CFTC’s **API‑based compliance scanner** into their contract‑creation workflow, conduct manual reviews for edge cases, and stay updated with the agency’s quarterly guidance bulletins.

**Q: Is there any possibility of the law being repealed or amended?**
A: While any repeal would require congressional action, the bipartisan support the bill received suggests it will remain in force for the foreseeable future. Amendments could be introduced to clarify ambiguous language, but the core prohibition is expected to stay intact.

---
**Source:** [*Original Article*](https://www.theverge.com/news/1063637/death-bets-prediction-market-law)


{{< comments >}}
