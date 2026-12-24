---
title: "LinkedIn Influences: Tag Spotify Books & Podcasts"
date: 2026-12-24T16:20:11.705711+05:30
draft: false
images: ["https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/linkedin-teams-up-with-spotify-so-you-can-tag-books-and-podcasts-that-have-influenced-you.webp"]
thumbnail: "https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/linkedin-teams-up-with-spotify-so-you-can-tag-books-and-podcasts-that-have-influenced-you.webp"
description: "LinkedIn adds an Influences section under Experience, letting users tag Spotify audiobooks and podcasts, reshaping recommendations and side‑hustle pay."
categories: ["Business"]
tags: ["LinkedIn", "Spotify", "Professional Networking"]
---

## What’s New in LinkedIn’s Influences Section

LinkedIn’s product team has introduced a fresh profile block called **Influences**, positioned directly beneath the traditional “Experience” section. The block is more than a decorative addition; it serves as a curated showcase of the media, people, and ideas that have shaped a member’s professional journey.

Key components of the Influences block include:

1. **Spotify‑linked media tagging** – Users can attach Spotify URLs for audiobooks and podcasts that they credit as career‑defining.
2. **People‑tagging** – Preset phrases such as “work with anywhere” or “destined for big things” let members highlight mentors, collaborators, or industry leaders.
3. **Revamped recommendation placement** – Existing written recommendations are now displayed in a more prominent slot inside the Influences area, while the classic long‑form recommendation remains available outside the block.
4. **Endorsements & informal recommendations as feed posts** – The platform is nudging users to share quick endorsement snippets directly to their feed, making them easier for recruiters to spot.

Lakshman Somasundaram, Senior Director of Product at LinkedIn, summed up the motivation:

> “**With Gen Z becoming more and more of the predominant user on our platform, we're seeing this kind of emergence of individuals really wanting to showcase their authentic selves and bringing their full selves to work**,”

The rollout is currently in phased deployment, with no exact launch date disclosed.

## Technical Integration with Spotify

The partnership with Spotify hinges on a set of API calls that retrieve metadata for audiobooks and podcasts. When a member pastes a Spotify link, LinkedIn’s backend validates the URI, fetches the title, cover art, and duration, and stores a reference in the user’s profile schema.

### Data Flow Overview

1. **User Action** – Member clicks “Add Media” inside Influences and pastes a Spotify URI.
2. **OAuth Verification** – LinkedIn uses a client‑credential flow to request a short‑lived access token from Spotify’s token endpoint.
3. **Metadata Retrieval** – With the token, LinkedIn calls `GET https://api.spotify.com/v1/audio‑books/{id}` or the podcast equivalent.
4. **Caching Layer** – To reduce latency, the fetched metadata is cached for 24 hours in a Redis store.
5. **Profile Rendering** – The UI component renders the cover image, title, and a “Play on Spotify” button that opens the Spotify app or web player.

Because the integration is read‑only (LinkedIn does not push data back to Spotify), privacy concerns are minimal. Users retain control over which links are public, and LinkedIn respects Spotify’s content licensing by only displaying publicly available items.

## Why It Matters for Professionals and Recruiters

### Authentic

### Authentic storytelling

LinkedIn’s new Influences block gives members a structured way to narrate the *why* behind their career moves. By attaching a podcast episode that sparked a pivot into data science, or a book that shaped a leadership philosophy, professionals can turn a static résumé into a living story. Recruiters, who traditionally skim bullet‑point experience, now have contextual cues that explain *how* a candidate arrived at a skill set, making interview conversations richer and more focused.

### Benefits for recruiters and hiring managers

| Benefit | How Influences helps |
|---------|----------------------|
| **Deeper candidate insight** | Media tags surface the thought processes and learning habits of a candidate, revealing curiosity and continuous‑learning mindsets. |
| **Signal amplification** | Endorsements and informal recommendations that appear as feed posts are algorithmically highlighted, increasing the odds that a recruiter’s search surface surfaces the profile. |
| **Reduced bias** | By showcasing concrete influences (books, podcasts, mentors) rather than just titles, hiring teams can evaluate candidates on demonstrated interests and knowledge. |
| **Side‑hustle validation** | The experimental paid‑meeting feature lets freelancers showcase real‑world consulting gigs, giving recruiters proof of entrepreneurial experience. |

### Potential concerns and how LinkedIn addresses them

- **Privacy of listening habits** – Only the media a user deliberately adds to their Influences section becomes public. The OAuth flow is limited to read‑only metadata; LinkedIn never accesses a user’s full Spotify library.
- **Content moderation** – LinkedIn runs the same automated checks on Influences as it does on other profile fields, flagging copyrighted or inappropriate material. Users can report any offending tags.
- **Information overload** – To keep profiles clean, LinkedIn caps the number of media items (max 5) and people tags (max 3) per Influences block, encouraging thoughtful curation.

### The experimental paid‑meeting feature

While still in beta, the paid‑meeting tool integrates with LinkedIn’s existing “Open for Business” settings. Members can set an hourly rate, define available time slots, and receive Stripe‑powered payouts. This aligns with the broader “portfolio‑career” narrative Somasundaram highlighted, where professionals monetize expertise outside their primary employment.

> “**As portfolio careers take off more and more, we're seeing a world where people actually stand out and get hired based off the things they've actually done**,” – Lakshman Somasundaram

The feature is optional and appears only to users who opt‑in, ensuring that the core Influences experience remains free and universally accessible.

## What to expect next

LinkedIn has hinted that the Influences section will continue to evolve:

- **AI‑generated suggestions** – Future iterations may recommend media based on a member’s industry trends and skill endorsements.
- **Cross‑platform sharing** – Users could soon embed Influences snippets in personal websites or email signatures, extending the reach beyond LinkedIn’s own ecosystem.
- **Enhanced analytics for recruiters** – Dashboard widgets may surface aggregate data on which podcasts or books are most cited within a talent pool, informing employer branding strategies.

## Conclusion

The Influences block is more than a cosmetic tweak; it’s a strategic move to align LinkedIn with the way modern professionals consume knowledge and showcase expertise. By marrying Spotify’s vast audio catalog with a curated profile section, LinkedIn gives members a nuanced way to tell their career story, while giving recruiters richer signals to identify talent. As the platform experiments with paid side‑hustle meetings and AI‑driven recommendations, we can expect the line between a traditional résumé and a dynamic portfolio to blur even further.

---

## FAQ

**Q: Do I need a Spotify account to add media?**
A: No. You only need a public Spotify URL. LinkedIn fetches the metadata without requiring you to log into Spotify.

**Q: Can I edit or remove an Influences tag after publishing?**
A: Yes. The Influences block includes an “Edit” button that lets you add, reorder, or delete media and people tags at any time.

**Q: Will the paid‑meeting feature affect my profile’s visibility?**
A: The feature is optional and displayed only if you enable it. It does not impact the default profile ranking algorithm.

**Q: How many items can I add to Influences?**
A: Up to five media items (books, audiobooks, podcasts) and three people tags are allowed per profile.

**Q: Is there a cost to use Influences?**
A: The Influences section is free for all LinkedIn members. The paid‑meeting tool incurs Stripe transaction fees only when a meeting is booked.

---
**Source:** [*Original Article*](https://www.engadget.com/2348772/linkedin-teams-up-with-spotify-so-you-can-tag-books-and-podcasts-that-have-influenced-you/)


{{< comments >}}
