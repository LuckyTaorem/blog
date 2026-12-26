---
title: "Elyx Launches Free Mac Design App Powered by AI"
date: 2026-12-26T16:01:59.634568+05:30
draft: false
images: ["https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/sketch-co-founders-launch-elyx-a-free-mac-app-for-designing-with-ai.webp"]
thumbnail: "https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/sketch-co-founders-launch-elyx-a-free-mac-app-for-designing-with-ai.webp"
description: "Elyx for Mac, built by Sketch co‑founders, leaves beta as a free design app that uses your existing ChatGPT or Claude subscription for AI edits."
categories: ["Creative/Design"]
tags: ["Elyx", "AI Design", "Mac"]
---

## Why Elyx Matters for Designers

The design landscape has long been split between two worlds: manual, pixel‑perfect manipulation and the emerging realm of AI‑assisted creativity. Elyx for Mac collapses that divide by embedding a conversational AI directly into the design canvas. The app’s most striking promise is its **zero‑cost entry point**—the software itself is free, and the AI engine draws on the user’s existing ChatGPT or Claude subscription. This model removes the financial barrier that has kept many designers from experimenting with generative tools.

Beyond pricing, Elyx’s **context‑aware command** (⌘‑J) changes how designers think about iteration. Instead of toggling between a design tool and a separate chat window, a designer can select an object, invoke the AI, and type a natural‑language instruction such as “Make this stand out more.” The AI receives the entire file state and the current selection, allowing it to understand pronouns like “this” without ambiguity. This immediacy mirrors the workflow of Sketch, the very platform its creators built, but adds a layer of intelligence that can accelerate routine tweaks, explore alternative layouts, and even suggest accessibility improvements.

For teams that already rely on Apple hardware, Elyx’s macOS‑only focus means tight integration with native features—system‑wide shortcuts, Apple Silicon performance, and the ability to store design files alongside source code in a Git repository. The result is a tool that feels native to the Mac ecosystem while offering a **new paradigm of AI‑first design**.

## Technical Breakdown of Elyx’s AI Workflow

Elyx’s architecture can be divided into three logical components:

1. **Canvas & Selection Engine**
   The core of the app is a lightweight vector canvas that mirrors the interaction model of classic design tools. When a user selects an element, the engine records the object’s identifier, geometry, style attributes, and layer hierarchy. This metadata is packaged into a JSON payload that travels with every AI request.

2. **AI Bridge Layer**
   The bridge is a thin client that forwards the payload to the user’s chosen large‑language model (LLM) endpoint—either OpenAI’s ChatGPT or Anthropic’s Claude. Because the bridge does not host the model, it inherits the security and privacy guarantees of the provider. The request includes:
   - The full document state (as plain‑text `.elyx` JSON)
   - The selected object’s ID
   - The natural‑language prompt entered after ⌘‑J
   The LLM returns a set of edit instructions (e.g., “increase opacity to 80%”, “add a 4 pt drop shadow”). Elyx parses these instructions and applies them directly to the canvas.

3. **Plain‑Text `.elyx` File Format**
   Every change—whether AI‑generated or manual—is serialized to a human‑readable `.elyx` file. The format is essentially a line‑delimited JSON diff, making it **Git‑friendly**. Designers can commit design iterations alongside code, review changes with `git diff`, and even roll back to previous states without a proprietary binary format.

### Free Plugins for Claude Code and Codex

Elyx extends its reach beyond the desktop app with two free plugins:

- **Claude Code Plugin** – Allows Claude Code to read and edit the same `.elyx` file, enabling developers to generate UI components directly from design specifications.
- **Codex Plugin** – Provides a similar bridge for OpenAI’s Codex, letting developers pull design data into code generators even when the Mac app is closed.

These plugins reinforce the **design‑to‑code pipeline**, a long‑standing goal for UI teams seeking tighter collaboration between designers and engineers.

## Integration with Existing AI Subscriptions

One of Elyx’s most pragmatic decisions is to **leverage existing AI subscriptions**. Users who already pay for ChatGPT Plus, ChatGPT Enterprise, or Claude Pro can immediately activate AI editing without additional cost. This approach solves two problems:

- **Cost Predictability** – Teams can budget for a single AI subscription rather than juggling multiple vendor licenses.
- **Vendor Flexibility** – Designers can switch between ChatGPT and Claude on the fly, comparing output quality for specific tasks (e.g., typography suggestions vs

…typography suggestions vs layout re‑balancing). The bridge simply swaps the endpoint URL and API key, so the same UI works regardless of which model you prefer.

### Real‑world Example: Making the Pause Button Pop

The launch post showcases a quick, AI‑driven tweak to a “Now Playing” screen for Apple Watch. The designer selects the circular pause icon, hits **⌘‑J**, and types:

> “Make this stand out more and add a subtle glow.”

Within seconds, the AI returns a set of instructions that:

1. Increases the icon’s contrast against the background.
2. Adds a 2 pt outer glow with 30 % opacity.
3. Shifts the icon’s position by 4 px to align with the visual rhythm of the surrounding text.

The result is a noticeably clearer pause button that passes a quick accessibility check (WCAG AA contrast) without the designer manually fiddling with layer effects. The entire edit is recorded in the `.elyx` file, and a `git commit` later shows a concise diff:

```diff
- "opacity": 0.6,
+ "opacity": 0.9,
- "glow": null,
+ "glow": {"radius":2,"opacity":0.3}
```

### Pricing & Availability

| Item | Cost | Notes |
|------|------|-------|
| **Elyx for Mac** | **Free** | Download from the official website or the Mac App Store. |
| **Claude Code Plugin** | Free | Requires a Claude Pro or Enterprise subscription for API usage. |
| **Codex Plugin** | Free | Works with any active OpenAI API plan (including free tier). |
| **AI usage** | Pay‑as‑you‑go | Billed by the underlying provider (ChatGPT or Claude) according to your existing plan. |

Elyx ships with a built‑in “Connect AI” wizard that detects whether you have an active OpenAI or Anthropic API key stored in your macOS keychain. If none is found, the wizard offers a one‑click link to the provider’s subscription page.

### What’s Next for Elyx

The co‑founders hinted at a roadmap that includes:

- **Cross‑platform support** – A lightweight iPadOS companion that syncs `.elyx` files via iCloud, letting designers sketch on the go and then finish AI edits on a Mac.
- **Team collaboration** – Real‑time shared canvases and role‑based permissions, similar to Figma’s multiplayer mode but still anchored in a Git‑centric workflow.
- **Custom AI agents** – The ability to plug in self‑hosted LLMs (e.g., Llama 3) for organizations with strict data‑privacy requirements.
- **Design system integration** – Direct import of Sketch, Figma, or Adobe XD libraries, converting them into `.elyx` components that the AI can reference.

These features suggest that Elyx aims to become a bridge not just between designers and AI, but also between design tools, codebases, and collaborative workflows.

## Conclusion

Elyx for Mac arrives at a moment when AI‑augmented creativity is moving from novelty to necessity. By making the core app free, leveraging existing ChatGPT or Claude subscriptions, and persisting every change in a human‑readable, Git‑friendly format, the Sketch co‑founders have tackled three long‑standing pain points: cost, workflow friction, and version‑control opacity. The **⌘‑J** command turns a design canvas into a conversational partner, while the plain‑text `.elyx` format ensures that designers can stay within their existing development pipelines.

If you’re already paying for an LLM and spend any amount of time tweaking UI elements, Elyx is worth a download. Even if you’re skeptical about AI‑generated design decisions, the ability to preview, accept, or reject each instruction gives you full editorial control. In short, Elyx doesn’t replace the designer—it amplifies the designer’s intuition with a responsive, context‑aware assistant.

## FAQ

**Q: Do I need a ChatGPT or Claude account to use Elyx?**
A: Yes. Elyx itself is free, but AI edits are processed by the LLM you connect (ChatGPT or Claude). Your existing subscription covers the usage; no extra fees are charged by Elyx.

**Q: Is my design data sent to OpenAI or Anthropic?**
A: Only the JSON payload that describes the current file and your prompt is transmitted to the selected provider. Elyx does not store any design data on its own servers.

**Q: Can I work offline?**
A: Manual editing works fully offline. AI‑powered commands require an internet connection because the LLM runs in the cloud.

**Q: How does version control work with `.elyx` files?**
A: The format is line‑delimited JSON diffs, making it ideal for Git. You can commit, branch, and revert design changes just like you would with source code.

**Q: Will there be a Windows version?**
A: The team has not announced a Windows build yet, but they have expressed interest in expanding to other platforms once the macOS experience is mature.

**Q: How do the Claude Code and Codex plugins differ?**
A: Both plugins read and write the same `.elyx` file format. Claude Code is optimized for Anthropic’s Claude models, while the Codex plugin targets OpenAI’s Codex endpoint, which is geared toward code generation rather than pure natural‑language responses.

**Q: Is there a limit to how many AI edits I can make per day?**
A: Limits are imposed by your underlying LLM subscription (e.g., token caps on ChatGPT Plus). Elyx itself does not enforce additional throttling.

**Q: Where can I download Elyx?**
A: From the official website (elyx.app) or directly via the Mac App Store. The download includes the core app and the two free plugins.

---
**Source:** [*Original Article*](https://9to5mac.com/2026/12/17/elyx-for-mac-sketch-creators/)


{{< comments >}}
