---
title: "Anthropic Launches $100M Claude Catalog for AI‑Biology"
date: 2026-12-22T04:17:56.830187+05:30
draft: false
images: ["https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/anthropic-wants-to-solve-biology-it-needs-scientists-help.webp"]
thumbnail: "https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/anthropic-wants-to-solve-biology-it-needs-scientists-help.webp"
description: "Anthropic releases an open catalog of AI‑generated biological conjectures and pledges up to $100 million to fund scientists who validate them."
categories: ["Artificial Intelligence"]
tags: ["AI for Science", "Claude", "Anthropic"]
---

## Anthropic’s $100 Million Claude Conjecture Catalog: A New Frontier for AI‑Driven Biology

On a Thursday, WIRED reported that Anthropic, the AI research firm behind the Claude family of large language models, has made public an open catalog of **hundreds of AI‑generated biological conjectures**. The catalog, dubbed the “Claude conjecture catalog,” contains claims ranging from a potentially overlooked brain‑expressed gene to a novel family of programmable gene editors. To accelerate validation, Anthropic has earmarked **up to $100 million** for external scientists willing to test these ideas. The move signals a bold shift from AI‑only research to a hybrid model where machine‑generated hypotheses are paired with wet‑lab expertise.

## How the Catalog Was Built – From Raw DNA to Testable Claims

Anthropic’s internal molecular‑biology team spent the last two months prompting Claude agents to mine publicly available genomics repositories. The workflow can be broken down into three distinct stages:

1. **Data Ingestion via “Genome Gazing”**
   - Claude receives up to **64,000 letters of raw DNA** per prompt, drawn directly from databases such as NCBI and ENA.
   - No specialized bioinformatics pipelines are used; the model relies on its internal pattern‑recognition abilities to flag anomalies.

2. **Automated Conjecture Generation**
   - The model produces **tens of thousands of candidate discoveries** across diverse taxa.
   - Prompts are engineered to ask Claude to “spot noteworthy patterns” without any pre‑defined hypotheses, encouraging serendipitous insight.

3. **Human Curation**
   - Researchers like Stephen Fried (Johns Hopkins) and Seth Shipman (Gladstone Institutes) review the raw output, refine language, and select the most promising entries for the public catalog.

The resulting catalog lists each conjecture with a **claim, supporting evidence, importance, and suggested follow‑up research**. Highlights include:

- **Overlooked gene active in the human brain** – potential new target for neurodegenerative studies.
- **New family of shark smell receptors** – could inform bio‑inspired odor detection technologies.
- **Unusual antibodies in hippos** – may reveal novel immune mechanisms.
- **Programmable gene editors** – preliminary in‑house tests suggest a CRISPR‑like system with distinct PAM requirements.
- **DNA‑cutting enzyme from corals** – early assays show activity on double‑stranded DNA substrates.

Anthropic also released a **technical paper** that details four of these conjectures with preliminary experimental data, providing a concrete starting point for external labs.

## Funding Mechanisms: Turning Ideas into Experiments

Anthropic’s financial commitment is structured around two complementary programs:

| Program | Award | Duration | What It Covers |
|---------|-------|----------|----------------|
| **AI for Science** | **$20,000** in free Claude credits | 6 months | Model access for high‑impact biology projects |
| **Conjecture‑Testing Grant** | **$120,000 cash + $100,000 Claude credits** (initial) | Variable | Lab supplies, personnel, and compute for validating a specific conjecture |

Additional funding is available for teams that **publicly share results** (preprint, paper, or dataset) within six months, encouraging open science and rapid dissemination. The total pool of **$100 million** is intended to support a broad swath of the global research community, from academic labs to biotech startups.

Stephen Fried summed up the incentive model: “**From my perspective, that feels like a win‑win**.” Researchers gain substantial resources, while Anthropic gathers real‑world validation data to improve Claude’s scientific reasoning.

## Why It Matters: Scientific, Industry, and Societal Impact

### Accelerating Discovery Pipelines

Traditional hypothesis generation in biology often relies on incremental literature review and expert intuition. By outsourcing the ideation phase to a large language model, Anthropic hopes to **expand the hypothesis space** dramatically. The “tens of thousands” of raw candidates generated in two months dwarf the output of typical human brainstorming sessions.

### Democratizing Access to Cutting‑Edge AI

The **AI for Science** credits lower the barrier for labs that lack in‑house AI expertise. A small academic group can now run Claude on massive genomic datasets without hiring data scientists, aligning with broader trends in AI‑augmented research.

### Potential Commercial Upsides

If any of the conjectures translate into viable technologies—e.g., a new programmable gene editor or a coral‑derived nuclease—there could be **high‑value IP** opportunities for biotech firms. Early validation funded by Anthropic could de‑risk these assets for downstream investors.

### Cross‑Disciplinary Synergy

The initiative blurs the line between **computational biology** and **AI research**, fostering collaborations similar to those highlighted in the article on AI agents inside Frontier Labs. [Automated Auditing: AI Agents Inside Frontier

### Scientific Community Reaction

The announcement has sparked a lively debate among biologists, ethicists, and AI researchers.

* **Optimism from early adopters** – Stephen Fried, who helped curate the catalog, sees the program as a “new kind of scientific partnership.” He notes that his own lab has already earmarked a portion of its budget to test the **overlooked brain‑expressed gene** using CRISPR activation screens in induced pluripotent stem‑cell‑derived neurons.

* **Caution from skeptics** – Anshul Kundaje, a Stanford professor who studies the intersection of genomics and machine learning, warned that “the *intuition* and *taste* that seasoned scientists bring to hypothesis formulation are not easily encoded in a language model.” He added that many of the catalog’s entries may be “statistical flukes” that look promising only because of the sheer volume of suggestions.

* **Ethical concerns** – Seth Shipman raised a subtle but important point: “When we fund projects that are explicitly framed as ‘Claude‑generated,’ we risk turning the model into a marketing narrative rather than a neutral tool. The community must stay vigilant that the science, not the brand, drives the outcomes.”

* **Industry interest** – Several biotech startups have already reached out to Anthropic’s liaison team, expressing interest in the **coral‑derived DNA‑cutting enzyme** as a potential alternative to existing nucleases that may have lower immunogenicity.

Overall, the consensus is that while the initiative is **ambitious**, its success will hinge on rigorous, independent validation and transparent reporting.

### How to Apply for a Conjecture‑Testing Grant

Anthropic has set up a straightforward, three‑step application pipeline:

1. **Select a conjecture** – Browse the publicly hosted catalog (hosted on GitHub under the `anthropic/claude‑conjectures` repository). Each entry is tagged with a difficulty rating (Low/Medium/High) and a suggested experimental approach.

2. **Submit a proposal** – Fill out the online grant form, outlining:
   * The specific hypothesis you will test.
   * Experimental design, including controls and milestones.
   * Budget breakdown (personnel, reagents, equipment time).
   * Timeline (expected duration, with a hard deadline of six months for the first milestone).

3. **Peer review & award** – A mixed panel of Anthropic scientists and external experts evaluates proposals on scientific merit, feasibility, and alignment with open‑science principles. Successful teams receive a **grant agreement** that details the cash award, Claude credit allocation, and reporting requirements.

All awarded projects must **publish a preprint or peer‑reviewed paper, or deposit raw data in an open repository, within six months of completion** to be eligible for the secondary funding round (up to an additional $250,000 in cash and Claude credits).

### Timeline and Milestones

| Date | Milestone |
|------|-----------|
| **Dec 22, 2026** | WIRED story published; Claude conjecture catalog released. |
| **Jan 15, 2027** | Application portal opens for the first round of Conjecture‑Testing Grants. |
| **Mar 1, 2027** | Deadline for first‑round proposals. |
| **Apr 15, 2027** | Grant awards announced; Claude credits provisioned. |
| **Oct 15, 2027** | First batch of preprints/datasets due for secondary funding eligibility. |
| **Dec 31, 2027** | Anthropic releases an updated catalog incorporating validated findings and “failed” hypotheses. |

Anthropic has pledged to **publish quarterly progress reports** summarizing the number of grants awarded, experiments completed, and any validated discoveries that emerge.

### Potential Pitfalls and Mitigation Strategies

| Risk | Description | Anthropic’s Mitigation |
|------|-------------|------------------------|
| **False positives** | Large language models can hallucinate patterns that look biologically plausible but lack real signal. | Require **independent replication** in at least two labs before a conjecture is marked “validated.” |
| **Confirmation bias** | Researchers may unconsciously design assays that favor the model’s prediction. | Provide **standardized assay protocols** and encourage **blinded experimental design**. |
| **Data leakage** | Claude may have been trained on unpublished preprints, inadvertently “seeing” the answer. | Conduct a **post‑hoc audit** of training data for each conjecture; flag any that overlap with proprietary datasets. |
| **Intellectual‑property disputes** | Determining ownership of discoveries that stem from AI‑generated ideas can be murky. | Grants include a **clear IP clause** stating that any patents arising from funded work belong to the receiving institution, with Anthropic receiving a non‑exclusive, royalty‑free license for internal research. |

By building these safeguards into the program, Anthropic hopes to keep the focus on **robust, reproducible science** rather than headline‑grabbing claims.

### Looking Ahead: The Future of AI‑Generated Hypotheses

If the Claude conjecture catalog yields even a handful of high‑impact findings, it could reshape how **hypothesis generation** is approached across the life sciences. Some possible long‑term scenarios include:

* **Iterative AI‑lab loops** – Future versions of Claude might ingest experimental results in real time, refining its conjecture engine on the fly, effectively creating a closed‑loop discovery system.
* **Cross‑domain conjectures** – By training on multimodal data (e.g., protein structures, metabolomics, imaging), Claude could propose hypotheses that bridge traditionally siloed fields such as neurobiology and synthetic chemistry.
* **Open‑source conjecture ecosystems** – Community‑maintained repositories could host “living catalogs” where anyone can submit, vote on, or improve AI‑generated ideas, democratizing the ideation stage even further.

Anthropic’s $100 million pledge is a **significant bet** that AI can meaningfully augment the creative side of science—not just accelerate data analysis. Whether that bet pays off will be decided in the wet labs of universities and biotech firms over the coming year.

## Frequently Asked Questions (FAQ)

**Q: Do I need prior experience with large language models to apply?**
A: No. The grant provides Claude credits and technical support. Applicants only need a solid experimental plan and access to standard molecular‑biology equipment.

**Q: Can I test a conjecture that isn’t in the catalog?**
A: Yes. Researchers may submit “novel conjecture” proposals, but they must demonstrate that the idea originated from Claude output (e.g., provide the prompt and model response). Stand‑alone ideas are better suited for the regular AI for Science credit program.

**Q: What if my project fails to validate the hypothesis?**
A: Failure is an expected outcome. Anthropic encourages transparent reporting of negative results; such data will be added to the catalog as “unvalidated” entries, helping the community avoid duplicated effort.

**Q: How are Claude credits measured?**
A: Credits correspond to compute time on Anthropic’s Claude‑3‑Sonnet model. The $100,000 credit award roughly equals 2,000 GPU‑hours, enough for extensive genome‑wide analyses.

**Q: Will Anthropic publish the results of the funded projects?**
A: Anthropic will aggregate anonymized performance metrics (e.g., number of validated conjectures) in its quarterly reports, but the scientific publications remain the property of the funded investigators.

**Q: Are there any geographic restrictions?**
A: Grants are open to institutions worldwide, provided they comply with local export‑control regulations and can legally receive U.S. research funding.

## Conclusion

Anthropic’s **Claude conjecture catalog** represents a bold experiment at the intersection of artificial intelligence and biological discovery. By coupling a massive, model‑generated hypothesis pool with a substantial funding engine, the company is inviting the global research community to put Claude’s “intuition” to the test. The initiative could accelerate the pace of discovery, democratize access to cutting‑edge AI tools, and perhaps uncover novel biology that would have otherwise remained hidden.

At the same time, the program underscores the importance of **rigorous validation, open reporting, and critical oversight**—especially when a commercial entity’s brand is tied to scientific outcomes. As the first wave of grants rolls out in early 2027, the eyes of both the biotech industry and the academic world will be on the labs that turn Claude’s speculative sentences into concrete, reproducible data.

If the collaboration succeeds, we may soon see a new research paradigm where **AI‑generated hypotheses are as routine as grant applications**, fundamentally reshaping how we explore the living world.

---
**Source:** [*Original Article*](https://www.wired.com/story/anthropic-wants-to-solve-biology-it-needs-scientists-help/)


{{< comments >}}
