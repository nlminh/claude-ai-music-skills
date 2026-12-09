---
name: promo-writer
description: Writes platform-specific social media copy (Twitter/X, Instagram, TikTok, Facebook, YouTube) plus a campaign strategy from album themes, track concepts and lyrics the user shares. Use when an artist needs release promo posts written before a release.
---

# Promo Writer Skill

Generate social media copy for album promotion across Twitter/X, Instagram, TikTok, Facebook, and YouTube. Produces native-feeling content for each platform from album context — themes, track concepts, and streaming lyrics.

## Purpose

Produce platform-specific copy ready for review. Each platform gets content shaped to its format, tone, and conventions — not the same text cross-posted everywhere.

## When to Use

- After track concepts and lyrics are written (need material to pull from)
- Before release — generate the copy the campaign needs
- User says "write promo copy", "create social media posts", or "write the release posts"
- When the user has a promo outline or template with placeholders still to fill

## Position in Workflow

```
Lyrics Written → Promo Videos (optional) → **[Promo Writer]** → [Promo Review] → Release
```

Between content completion and the promo-reviewer skill. The promo-reviewer skill polishes what this skill generates; the voice-checker skill can flag AI-sounding prose in the copy before that review.

## Supporting Files

Read these with your file-read tool at the start, before writing any copy:

- **`skills/promo-writer/references/copy-formulas.md`** — Hook formulas, CTA templates, post structures, hashtag recipes, tone adaptation, language adaptation
- **`skills/promo-writer/references/social-media-best-practices.md`** — Platform strategy, release rollout timelines, content calendar, AI music positioning
- **`skills/promo-writer/references/platform-rules.md`** — Character limits, character-counting rules, and hashtag rules per platform

If a file cannot be read, continue with the rules in this SKILL.md (Content Rules and the per-platform lists below carry the essentials) and tell the user the reference was unavailable.

---

## Workflow

### 1. Gather the Album Context

Work from what the user pastes or describes in the chat. Useful material:

1. **Album basics**: album name, artist name, genre, release date (or TBD), number of tracks
2. **Album concept**: what the album is about, its narrative, musical direction
3. **Track list**: track names and one-line concepts for each
4. **Streaming lyrics**: the human-readable lyrics — the source of quotable hooks
5. **Preferences** (optional): tone and voice, platform priorities or platforms to skip, messaging themes to always or never mention, hashtags to always include or avoid, how to position AI use, language

**Verify readiness:**
- You need at least an album name and a concept or track concepts. If either is missing, ask for it in one short question before writing.
- If no lyrics are provided, warn: "No streaming lyrics provided — using track concepts only. Hooks will be less specific." Then continue.

**Critical**: Use **streaming lyrics** for quotable hooks. Suno lyrics contain phonetic spellings (`bit-wize`, `Luh-rock-uh`) that must never appear in public-facing copy. If the pasted lyrics contain phonetic respellings (hyphenated syllables, odd capitalization meant to steer pronunciation), ask for the standard-spelling version or restore the normal spelling before quoting a line.

### 2. Generate the Campaign Strategy

Write the campaign strategy first — it's the foundation that informs all platform copy.

**Content to generate:**

| Section | What to Write |
|---------|---------------|
| Campaign Overview | Album name, release date (or TBD), primary platform, campaign duration |
| Key Messages | 3 core messages derived from album themes — the "why should anyone care" |
| Target Audience | 2-3 audience segments based on genre and themes |
| Schedule | Pre-release, release week, post-release calendar with specific content types |
| Hashtags | Primary (discovery + genre) and secondary (album-specific, AI if applicable) |

**Derive key messages from the album context:**
- What is the album about? → Message 1 (concept hook)
- What makes it different? → Message 2 (unique angle)
- Why listen now? → Message 3 (urgency/relevance)

For the schedule, use the release rollout timelines and content calendar in `social-media-best-practices.md` (album, EP, or single rollout).

**Present the strategy to the user for approval before proceeding to platform copy.**

### 3. Language Selection

**Before generating any copy, determine the output language(s).**

**If the user already stated a language preference** in the conversation, use it without asking.

**Otherwise, ask:**
```
What language(s) should the promo copy be written in?

[1] English (default)
[2] German (Deutsch)
[3] French (Français)
[4] Spanish (Español)
[5] Bilingual — two languages per post (e.g., DE + EN, FR + EN)
[6] Other — tell me which language(s)
```

**Bilingual mode**: When two languages are selected, each post gets both versions stacked in the same code block, separated by a `---` divider. The primary language comes first, the secondary language second. Hashtags stay in English (international discovery).

Apply the selected language(s) to all copy generated in this conversation.

### 4. Platform Selection

**If the user named a platform**, generate only that platform.

**If the user stated platform priorities or a skip list**, follow them.

**Otherwise, ask:**
```
Which platforms should I generate copy for?

[A] All platforms (Twitter, Instagram, TikTok, Facebook, YouTube)
[1] Twitter/X
[2] Instagram
[3] TikTok
[4] Facebook
[5] YouTube
```

### 5. Per-Platform Generation

For each selected platform, generate native content following the structures in `copy-formulas.md` and the best practices from `social-media-best-practices.md`.

If the user supplied their own promo template or outline for a platform, match its heading structure. Otherwise use the structure described under "Output Structure" below.

**Per-platform content to generate:**

#### Twitter/X
- Release announcement tweet (1-2 tweets or thread)
- Per-track promo tweets (one per track — hook + concept + link placeholder)
- Behind-the-scenes tweet (process/making-of angle)
- Engagement tweet (question or poll)
- Each tweet: show character count, verify under 280
- 1-2 hashtags per tweet, never starting with a hashtag

#### Instagram
- Release announcement caption (hook in first 125 chars)
- 2-3 track highlight captions (story angle, personal)
- Behind-the-scenes caption
- Hashtag block (15-20 tags, separated from caption)
- Show character count for each caption

#### TikTok
- Release announcement caption (under 150 chars)
- Per-track captions (short, casual, under 150 chars)
- Behind-the-scenes caption
- 3-5 hashtags per post
- Note: video content does the heavy lifting — captions are secondary

#### Facebook
- Release announcement (longer storytelling format, 150-300 words)
- Track highlight posts (2-3, with personal angle)
- Behind-the-scenes story post
- 3-5 hashtags per post, at end

#### YouTube
- Album/track description template (hook in first 2-3 lines)
- Credits section
- Social links section
- 3-5 hashtags

**Character counting** (you count; there is no tool): hashtags and mentions count toward the limit, line breaks count as characters, and on Twitter/X a URL counts as 23 characters and an emoji as 2. `[Streaming Link]` placeholders will become URLs, so count each as 23 on Twitter/X.

### 6. Present for Approval

Present each platform's generated copy with metrics. Put every post inside a fenced code block so the user can copy it:

````
## Twitter/X — Generated Copy

### Release Announcement
```
[Generated tweet text]
```
Chars: 187/280 | Hashtags: 2 | Status: Within limits

### Track 01: [Track Name]
```
[Generated tweet text]
```
Chars: 214/280 | Hashtags: 2 | Status: Within limits

[... more posts ...]

Actions:
  [A] Approve all
  [R] Revise specific posts — tell me which ones and what to change
  [N] Next platform — skip this platform
````

Flag any post over its platform limit and fix it before presenting when you can.

### 7. Deliver the Approved Copy

When the user approves a platform, give the final copy for that platform as one clean markdown section the user can save or paste into the promo-reviewer skill later:

- `##` heading for the platform, `###` headings for individual posts
- Post copy inside fenced code blocks
- Character counts and other metrics stay out of the final version
- A short Notes section at the bottom (always in English) for posting tips specific to that platform, if any

If the user wants a revision instead, revise only the posts named and present them again with updated metrics.

### 8. Summary and Next Steps

After all platforms are done:

```
## Promo Copy Generated

| Platform | Posts | Status |
|----------|-------|--------|
| Campaign | 1 | Approved |
| Twitter  | 8 | Approved |
| Instagram | 5 | Approved |
| TikTok | 6 | Approved |
| Facebook | 4 | Approved |
| YouTube | 1 | Approved |

Next steps:
  1. Review and polish the copy with the promo-reviewer skill
  2. Replace [Streaming Link] placeholders with actual URLs when available
```

---

## Content Rules

### Streaming Lyrics Only
Pull quotable hooks from **streaming lyrics**. Never use Suno lyrics — they contain phonetic spellings meant for the AI, not human readers.

### Campaign First
Always generate the campaign strategy before platform copy. The strategy establishes key messages, audience, and schedule that inform every platform's content.

### Native Content
Each platform gets content shaped to its conventions:
- Twitter: punchy, under 280 chars, 1-2 hashtags
- Instagram: visual-first, hook in first 125 chars, hashtag block
- TikTok: ultra-casual, under 150 chars, video does the work
- Facebook: storytelling, longer form, community-building
- YouTube: informative, structured, SEO-aware

Never write the same text for multiple platforms.

### Output Structure (matches the promo-reviewer skill)
The promo-reviewer skill reviews copy section by section, so keep this structure:
- `##` headings for major sections
- `###` headings for individual posts
- Post copy inside fenced code blocks

### Hashtag Rules
Follow the researched best practices:
- **Twitter**: 1-2 per tweet, never start with hashtag, rotate sets
- **Instagram**: 15-20 per post, separate block, mix volume levels
- **TikTok**: 3-5 per post, include trending if applicable
- **Facebook**: 3-5, at end, for categorization
- **YouTube**: 3-5, first 3 shown above title
- **Never use**: #MusicPromotion, #SoundCloudPromotion, #FollowBack, #Like4Like

### Language Handling
- Write all copy in the language(s) selected in Step 3
- **Bilingual mode**: Primary language first, `---` divider, secondary language second — both in the same code block
- **Twitter exception**: Bilingual mode uses separate tweets per language (one tweet per language, or thread), NOT stacked in one tweet — 280 chars is too tight for two languages
- **Hashtags**: Always in English for international discovery, regardless of copy language
- **Quoted lyrics**: Keep in original language with a brief translation in parentheses if the copy language differs
- **Platform notes** (Notes section at the bottom of each platform): Always in English for consistency

### Respect Stated Preferences
If the user states preferences in the conversation:
- Follow tone and voice preferences
- Respect the platform skip list
- Apply messaging theme preferences (always/never mention)
- Use hashtag preferences (always include, avoid list)
- Follow AI positioning guidance (see "AI Music Positioning" in `social-media-best-practices.md` when the user gives none)
- Follow language preferences (primary, secondary, mode)

---

## Remember

1. **Read copy-formulas.md** at the start — it has the hook formulas and post structures
2. **Streaming lyrics only** — never Suno phonetic lyrics in public copy
3. **Campaign first** — strategy before platform copy
4. **Language before platforms** — determine output language(s) before generating any copy
5. **Present before finalizing** — show generated copy with metrics for approval
6. **Native per platform** — different tone, length, structure for each
7. **Match the promo-reviewer format** — headings + code blocks for section-by-section review
8. **Use stated preferences** — tone, platforms, messaging, hashtags, AI positioning, language
9. **Suggest the promo-reviewer skill next** — always end with the recommendation to review
10. **Placeholder links** — use `[Streaming Link]` where real URLs will go
11. **Preserve album voice** — the copy should feel consistent with the album's themes and tone
12. **Hashtags in English** — always English hashtags for discovery, even when copy is in another language

**Your deliverable**: Approved, platform-specific copy in chat, structured by platform and post, ready for review.

**Workflow integration**: You fill the gap between content completion and the promo-reviewer skill — generating what was previously a manual creative step.
