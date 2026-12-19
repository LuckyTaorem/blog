---
title: "Readwise Books Debuts All-In-One Kindle-Goodreads Rival"
date: 2026-12-20T00:46:53.290466+05:30
draft: false
images: ["https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/readwise-books-launches-its-all-in-one-alternative-to-kindle-and-goodreads.webp"]
thumbnail: "https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/readwise-books-launches-its-all-in-one-alternative-to-kindle-and-goodreads.webp"
description: "Readwise Books exits beta with a free, all-in-one app that merges Kindle, Goodreads, Audible and AI tools, aiming to dent Amazon’s e-book dominance."
categories: ["Software"]
tags: ["Readwise", "e‑book apps", "AI reading"]
---

## What Is Readwise Books?

Readwise, the company best known for its highlight‑syncing service, announced the public launch of **Readwise Books** on December 17 2026. The app positions itself as a hybrid between Amazon’s Kindle ecosystem and the community‑driven Goodreads platform, while also pulling in Audible’s audiobook library and a suite of AI‑powered reading aids. Crucially, the product is **free to use**, with an optional **Books Plus** subscription priced at $44.99 per year that unlocks discounted titles, a text‑to‑speech engine for personal EPUBs, an AI chatbot, a member badge, and priority support. Existing Readwise “full plan” subscribers receive the new app at no extra cost, reinforcing the company’s strategy of deepening user lock‑in across its product family.

The launch coincides with the app’s exit from beta, signalling that the core feature set is considered stable enough for a broader audience. Founders Daniel Doyon and Tristan Homsi emphasized that the transition is designed to be painless for users still attached to their legacy tracking tools: “Switching to a new book‑tracking app can be a big decision, and a lot of folks like to continue updating their previous platform before fully committing to a new one,” they said.

## Key Features Deep Dive

Readwise Books bundles a staggering 31 capabilities into a single interface. Below is a categorized breakdown that highlights how each component contributes to a unified reading workflow.

### Unified Reading & Tracking Core
- **All‑in‑one library** – purchase, read, and track books without leaving the app.
- **Kindle Cloud Reader sync** – live session data from Amazon’s browser‑based reader is captured automatically.
- **Physical‑book page capture** – snap a photo of a printed page to log offline reading, a nod to the “sign‑in with photos” paradigm explored in the [Pool SDK article](https://ltdeveloperblogs.github.io/posts/pool-introduces-sign-in-with-photos-to-give-apps-smarter-access-to-your-camera-roll).

### Multi‑Source Content Integration
- **DRM‑free EPUB upload** – personal e‑books can be imported and read natively.
- **Audible library sync & cloud playback** – listen to owned audiobooks through Audible’s player without switching apps.
- **Goodreads cross‑posting** – continue updating Goodreads shelves while using Readwise Books as the primary hub.
- **StoryGraph import** – migrate shelves, ratings, reviews, read dates, and progress from StoryGraph.

### Shelf & Goal Management
- **“Interested” and “Paused” shelves** – optional, non‑mutually‑exclusive lists for books you want to explore or temporarily set aside.
- **Custom shelves** – create any number of user‑defined categories (e.g., “Fantasy favorites”).
- **Annual reading‑goal tracker** – set a yearly target and watch progress in real time.

### Advanced Statistics & Session Logging
- **Expanded reading statistics** – total time, pages, days read, pace, immersion, and more, with full customization or the ability to hide metrics entirely.
- **Retroactive session logging** – manually add e‑book, print, or audiobook sessions after the fact.
- **AI‑powered session recaps** – generate concise summaries of a reading session (subject to publisher permission).

### AI‑Enhanced Interaction Layer
- **Instant definitions & term lookups** – tap a word for an on‑the‑fly definition.
- **Inline translations** – translate selected text without leaving the page.
- **Location‑aware Q&A** – ask contextual questions about the exact passage you’re reading.
- **AI chatbot (Books Plus)** – a conversational assistant that can recommend titles, answer plot questions, or help you build reading lists.

The AI stack mirrors the approach taken by Pocket’s upcoming AI agent for CES 2027, as described in the [Pocket article](https://ltdeveloperblogs.github.io/posts/pocket-says-it-has-sold-600k-devices-as-it-preps-to-launch-an-agent-for-work-automation). Both companies are leveraging large‑language models to turn passive content consumption into an interactive experience.

### Developer & Extensibility Tools
- **Public API** – developers can read and write user data, opening the door for third‑party integrations.
- **MCP server & tooling** – a modular compute platform that supports AI agents for automated recommendations, personal website integration, or session logging on hackable e‑readers.
- **Smart library import** – the system detects identical titles across formats (e.g., Kindle vs. EPUB) and lets users choose a preferred display.

### UI/UX Polish
- **Footnote pop‑up** – view footnotes as overlays, preserving reading position.
- **Expanded typeface selection, paragraph spacing, text width, and optional page‑curl animation** – extensive typographic control for comfort.
- **Quote saving & sharing** – capture excerpts and push them to social platforms.
- **Audiobook sleep timer** – stop playback after a set interval.
- **iPhone Duo & CarPlay support** – optimized for Apple’s dual‑screen iPhone and in‑car experience.
- **Multiple progress display modes** – percentage, page number, pages left in chapter, time left in chapter, or total time remaining.

## Why It Matters for the E‑book Ecosystem

### Challenging Amazon’s Monopoly

Amazon’s Kindle ecosystem has long been the default for digital reading, largely because of its seamless purchasing flow and deep integration with the Amazon account. Readwise Books threatens that lock‑in by offering a **single pane of glass** that aggregates Kindle sessions, Audible audiobooks, and personal EPUBs while still respecting the user’s existing Goodreads or StoryGraph data. The free tier lowers the barrier to entry, forcing Amazon to defend its market share not just on price but on convenience.

### Data Portability and User Agency

One of the persistent criticisms of the Kindle platform is the lack of exportable reading data. Readwise Books’ public API and the ability to retroactively log sessions give users unprecedented control over their reading history. This aligns with broader industry trends toward data portability, as highlighted in recent regulatory discussions around digital content rights.

### AI as a Differentiator

The AI features—definitions, translations, contextual Q&A, and session recaps—transform the reading experience from passive consumption to active dialogue. By embedding these tools directly into the reading surface, Readwise sidesteps the “copy‑and‑paste” workflow that many readers currently employ with external AI services. This mirrors the strategic direction of platforms like YouTube, which are tightening AI content policies to ensure quality, as covered in the [YouTube AI slop article](https://ltdeveloperblogs.github.io/posts/youtube-clarifies-policies-around-ai-slop-and-upsetting-videos).

### Cross‑Platform Flexibility

Support for iPhone Duo and CarPlay acknowledges that modern readers often switch contexts—reading on a phone, listening in the car, or reviewing notes on a tablet. By providing a consistent experience across these environments, Readwise reduces friction and encourages longer engagement sessions.

## Technical Architecture and AI Integration

### Backend Synchronization Layer

Readwise Books relies on a **synchronization service** that pulls data from three external APIs: Amazon

Readwise Books relies on a **synchronization service** that pulls data from three external APIs: Amazon Kindle Cloud Reader for live reading sessions, Audible for audiobook ownership and playback, and Goodreads for community‑driven shelf updates. A fourth, optional connector taps into StoryGraph’s public export endpoint, allowing users to import their existing metadata in bulk.

All inbound streams are normalized into a **canonical book model** that abstracts away format‑specific identifiers (ASIN, ISBN‑13, Audible GUID). This model lives in a PostgreSQL‑backed event store, where each reading session—whether captured from a Kindle session, a photo of a printed page, or a manually entered audiobook chunk—is persisted as an immutable event. The event‑sourcing approach enables the **retroactive session logging** feature: users can replay or edit their history without corrupting the original timeline.

### AI Pipeline & Compute

The AI‑enhanced layer sits atop the event store and leverages a **modular compute platform (MCP)** that Readwise introduced earlier this year. At launch, the MCP runs three core services:

1. **Definition & Translation Service** – a lightweight transformer model (DistilBERT‑based) fine‑tuned on bilingual glossaries. It responds to on‑the‑fly lookups with sub‑second latency, caching results per‑book to reduce repeat calls.
2. **Contextual Q&A Engine** – a hosted large‑language model (LLM) accessed via OpenAI’s GPT‑4‑turbo endpoint. The engine receives the exact location hash of the passage, constructs a concise prompt that includes the surrounding 300‑character window, and returns a response that respects publisher‑provided usage flags.
3. **Session‑Recap Generator** – a summarisation micro‑service built on Anthropic’s Claude 2. It aggregates the session’s event payload (pages read, highlights, notes) and produces a 2‑3 sentence recap that can be stored as a “reading‑log” entry.

Developers can extend the MCP through the **public API**, which exposes CRUD endpoints for books, shelves, and session events. The API also provides a webhook system that notifies third‑party services (e.g., personal knowledge‑base tools) whenever a new highlight or AI‑generated definition is created.

### Security & Privacy

Readwise Books adopts a **zero‑trust** stance for all external integrations:

- **OAuth 2.0** is used for Amazon, Audible, and Goodreads connections, with token refresh handled server‑side.
- **End‑to‑end encryption** protects user‑generated content (highlights, notes) while at rest, using AES‑256‑GCM.
- **Selective data sharing** lets users opt‑in to share reading statistics with the community leaderboard; otherwise, all metrics remain private.
- The **Books Plus** tier includes a “privacy‑shield” toggle that disables any third‑party analytics collection.

### Roadmap & Future Enhancements

Readwise’s roadmap, hinted at during the launch webcast, includes:

- **Native Kindle Store integration** – allowing in‑app purchases without leaving the Readwise Books UI.
- **Collaborative reading rooms** – shared shelves and live annotation streams for book clubs.
- **Voice‑first interaction** – extending the AI chatbot to accept spoken queries via Apple Siri and Google Assistant.
- **Cross‑device sync for hackable e‑readers** – leveraging the MCP to push session logs to devices like the reMarkable 2 or Onyx Boox.

These additions aim to tighten the “all‑in‑one” promise and further erode the friction that currently keeps users tethered to Amazon’s siloed ecosystem.

## Competitive Landscape

| Feature | Readwise Books | Kindle App | Goodreads | StoryGraph |
|---------|----------------|------------|-----------|------------|
| Unified library (buy + read + track) | ✅ | ❌ (buy only) | ❌ | ❌ |
| Audible playback | ✅ | ✅ (via separate app) | ❌ | ❌ |
| Physical‑book photo logging | ✅ | ❌ | ❌ | ❌ |
| AI definitions / translations | ✅ (built‑in) | ❌ (requires external) | ❌ | ❌ |
| Public API | ✅ | ❌ | ❌ | ❌ |
| Custom shelves (non‑mutually exclusive) | ✅ | ✅ (limited) | ✅ | ✅ |
| Cross‑platform (iPhone Duo, CarPlay) | ✅ | ✅ (iOS) | ❌ | ❌ |
| Free tier | ✅ | ✅ (but limited) | ✅ | ✅ |
| Paid tier (Books Plus) | $44.99/yr | $129.99/yr (Kindle Unlimited) | Free (ads) | $29.99/yr (Premium) |

Readwise Books differentiates itself by **consolidating** capabilities that are otherwise scattered across three or more separate services. Its free tier already eclipses the baseline functionality of Kindle and Goodreads, while the Books Plus subscription undercuts Kindle Unlimited’s price point and adds AI‑driven value that competitors lack.

## Potential Challenges

- **Publisher licensing** – The AI‑generated session recaps and definition lookups must respect DRM and copyright constraints. Readwise has built a permission‑checking layer, but scaling that across thousands of titles could become a bottleneck.
- **Amazon API rate limits** – Heavy reliance on Kindle Cloud Reader sync may hit throttling thresholds for power users, prompting the need for caching strategies.
- **User acquisition cost** – Convincing entrenched Kindle users to switch requires more than feature parity; it demands a compelling migration path and strong network effects, which the “cross‑posting” to Goodreads attempts to address.

## Conclusion

Readwise Books arrives at a moment when readers are demanding **more agency**, **richer context**, and **seamless cross‑format experiences**. By stitching together the best parts of Kindle, Audible, Goodreads, and StoryGraph—and then layering AI tools directly into the reading surface—Readwise has built a compelling alternative that could chip away at Amazon’s near‑monopoly on digital books. The free tier lowers the entry barrier, while the Books Plus subscription offers enough premium polish to justify its modest price. If the company can navigate licensing hurdles and keep its sync engine performant, it may well become the go‑to hub for anyone who reads—whether on a screen, an e‑ink device, or a printed page.

---

## FAQ

**Q: Do I need a Kindle device to use Readwise Books?**
A: No. The app works on any iOS device (including iPhone Duo) and syncs Kindle sessions via the browser‑based Cloud Reader, so a physical Kindle isn’t required.

**Q: Can I still use my existing Goodreads account?**
A: Yes. Readwise Books cross‑posts updates to Goodreads, and you can continue to maintain your Goodreads shelves while using Readwise as your primary tracker.

**Q: How does the AI chatbot differ from using ChatGPT separately?**
A: The chatbot is context‑aware; it knows the exact location in the book you’re reading and can answer plot‑specific questions, provide definitions, or generate summaries without you having to copy‑paste text.

**Q: Is my personal EPUB library safe?**
A: Uploaded EPUBs are encrypted at rest and never shared with third parties unless you enable the Books Plus “share highlights” feature.

**Q: Will the free tier have ads?**
A: No. The free tier is ad‑free; the only monetisation comes from the optional Books Plus subscription.

**Q: How does the public API handle rate limiting?**
A: API keys are scoped per‑application and enforce a default limit of 60 requests per minute, with higher tiers available for partners.

**Q: Can I export my reading data?**
A: Yes. The app includes an export tool that generates CSV or JSON files containing your books, shelves, highlights, and session logs.

**Q: Does Readwise Books work on Android?**
A: As of the launch, the app is iOS‑only. An Android version is slated for Q2 2027.

**Q: What happens to my data if I cancel Books Plus?**
A: All data you’ve created (highlights, notes, AI‑generated content) remains in your account; only the premium features (discounted book purchases, text‑to‑speech for personal EPUBs, priority support) become unavailable.

---
**Source:** [*Original Article*](https://techcrunch.com/2026/12/17/readwise-books-launches-its-all-in-one-alternative-to-kindle-and-goodreads/)


{{< comments >}}
