---
name: promo-reviewer
description: Reviews and polishes social media promo copy the user pastes, one post at a time, with character counts, hashtag counts and platform-limit checks for Twitter/X, Instagram, TikTok, Facebook and YouTube. Use before a release to approve, shorten, punch up or retone each post.
---

# Promo Reviewer Skill

Interactive review and polish of album promo copy. Walk through each post, approve or revise, and hand back the polished copy.

## Purpose

After promo copy is written, this skill provides structured review before release. Each post is presented with character counts, hashtag counts, and platform limit compliance. The user chooses actions (approve, revise, shorten, punch up, etc.) and the polished copy is returned in chat.

## When to Use

- After the promo-writer skill generates initial copy
- After the user writes promo copy themselves (manually or during release prep)
- Before release — final polish pass on social media copy
- User says "review promo copy" or "polish the twitter posts for [album]"
- When promo copy exists but hasn't been reviewed

## Position in Workflow

```
Promo Videos (optional) → [Promo Writer] (or manual) → **[Promo Review]** → Release
```

Between writing the promo copy and release. The voice-checker skill can flag AI-sounding prose before this review.

## Supporting Files

- **`skills/promo-reviewer/references/platform-rules.md`** — Per-platform character limits, character-counting rules, hashtag rules, tone guidelines, placeholder detection, common issues. Read it with your file-read tool at the start of the review.

If the file cannot be read, use the limits and focus points in "Platform-Specific Review Focus" below and tell the user the reference was unavailable.

---

## Workflow

### 1. Collect the Copy

Work from the copy the user pastes or uploads. It may be one post, one platform, or a full promo document (for example the output of the promo-writer skill, with `##` platform headings, `###` post headings, and posts in code blocks). If nothing has been shared yet, ask in one short question for the copy and which platform(s) it is for.

**Identify which platforms are present and populated.** A section is "populated" if it contains text beyond template markers — post copy that isn't only `[placeholder text]`. Recognized platforms: Campaign (strategy), Twitter/X, Instagram, TikTok, Facebook, YouTube. When a post's platform isn't labeled, infer it from headings or ask.

**Report status:**
```
## Promo Copy Status

| Platform | Status |
|----------|--------|
| Campaign | Populated |
| Twitter/X | Populated |
| Instagram | Template only |
| TikTok | Not provided |
| Facebook | Populated |
| YouTube | Template only |

3 of 6 platforms have copy ready for review.
```

If nothing is populated:
```
No promo copy found to review.

Options:
1. Generate promo copy with the promo-writer skill
2. Fill in your promo copy and paste it here
3. Skip promo review and proceed to release
```

### 2. Platform Selection

**If the user named a platform**, review only that platform.

**Otherwise, ask:**
```
Which platforms to review?

[A] All populated platforms (campaign, twitter, facebook)
[1] Campaign strategy
[2] Twitter/X posts
[3] Facebook posts
```

List only populated platforms as numbered options.

### 3. Section Parsing

For each selected platform:

1. **Split at heading boundaries** — `##` and `###` headings delineate sections
2. **Extract code blocks** — content inside fences is the actual post copy (if the user pasted plain text without fences, treat each clearly separated post as one section)
3. **Identify reviewable sections** — sections with post copy containing non-placeholder text
4. **Count metrics** for each post (you count; there is no tool):
   - Character count (hashtags count toward the limit on all platforms; line breaks count as characters; on Twitter/X a URL counts as 23 characters, an emoji as 2, and mentions count)
   - Hashtag count
   - Line count
   - Platform limit compliance (from platform-rules.md)
5. **Thread detection** — if a post contains numbered tweets (1/, 2/, 3/), split into individual tweets and review each separately with per-tweet char counts

### 4. Per-Post Review Loop

For each reviewable section, present the post with context. Put the post copy in a fenced code block so the user can copy it:

````
## Twitter/X — Track 01: Track Title
```
Track one tells the story of [concept].

Listen now: [link]

#NewMusic #HipHop
```
Chars: 87/280 | Hashtags: 2 | Status: Within limits

Actions:
  [A] Approve — keep as-is
  [R] Revise — give feedback for rewrite
  [S] Shorten — make more concise
  [P] Punch up — make more engaging/attention-grabbing
  [H] Add hashtags — suggest relevant hashtags
  [T] Rewrite tone — specify tone (casual, professional, hype, etc.)
  [K] Skip — move to next without changes
````

**After any revision action (R, S, P, H, T):**

1. Generate the revised version
2. Present it with updated metrics
3. Offer follow-up:
````
Revised version:
```
[revised copy here]
```
Chars: 142/280 | Hashtags: 3 | Status: Within limits

  [A] Approve this version
  [R] Revise again — more feedback
  [D] Discard — revert to original
````

### 5. Campaign Strategy Special Handling

Campaign documents contain strategy tables and messaging, not code-block posts. Adjust the review approach:

- **Present each section** (Overview, Key Messages, Schedule, etc.) as a reviewable unit
- **Replace "Punch up"** with **"[M] Strengthen messaging"** — tighten the strategic language
- **Skip character limits** — campaign docs have no platform limits
- **Focus on**: clarity, consistency with album themes, actionable schedule entries, complete metadata fields

### 6. Hand Back the Updated Copy

After all sections for a platform are reviewed:

1. **Reconstruct the platform's copy** with approved/revised content in place, keeping the original headings and structure
2. **Present it as one clean block** the user can copy back into their document
3. **Confirm:**
```
Updated Twitter/X — 4 posts revised, 2 approved as-is, 1 skipped
```

Only hand back a reconstructed version if at least one section was revised. If all sections were approved as-is or skipped, say so and skip the reconstruction.

### 7. Progress Tracking

Between platforms, show a running summary:

```
## Review Progress

| Platform | Approved | Revised | Skipped | Limit Issues |
|----------|----------|---------|---------|--------------|
| Twitter  | 4        | 2       | 1       | 0            |
| Facebook | —        | —       | —       | —            |

Next: Facebook (5 sections to review)
Continue? [Y/n]
```

### 8. Session Summary

After all platforms reviewed:

```
## Promo Review Complete

| Platform | Approved | Revised | Skipped |
|----------|----------|---------|---------|
| Campaign | 3        | 1       | 0       |
| Twitter  | 4        | 2       | 1       |
| Facebook | 3        | 2       | 0       |
| **Total** | **10** | **5** | **1** |

Char limit compliance: All posts within platform limits

Updated copy handed back for:
  - Campaign (1 revision)
  - Twitter/X (2 revisions)
  - Facebook (2 revisions)

Next steps:
  1. Review any skipped posts if needed
  2. Add streaming links when available (replace [Streaming Link] placeholders)
  3. Ready for release
```

---

## Revision Guidelines

When revising posts, follow these principles:

### Shorten (S)
- Cut filler words ("really", "very", "just")
- Combine sentences where possible
- Prioritize the hook — lead with the most compelling element
- Respect platform limits (see platform-rules.md)

### Punch Up (P)
- Stronger verbs, more vivid language
- Add urgency or curiosity
- Open with a hook, not a description
- Keep the core message — just make it hit harder

### Add Hashtags (H)
- Suggest 3-5 relevant hashtags based on genre, album themes, platform norms
- Present options — user picks which to include
- Follow platform-specific hashtag conventions (see platform-rules.md)
- Never exceed platform maximum

### Rewrite Tone (T)
- Ask user for target tone before rewriting
- Common tones: casual, professional, hype, mysterious, storytelling, urgent
- Preserve factual content — only change voice and style
- Match tone to platform expectations

### Strengthen Messaging (M) — Campaign only
- Tighten strategic language
- Make key messages more memorable and quotable
- Ensure schedule entries are specific and actionable
- Verify consistency between messaging and album themes

---

## Platform-Specific Review Focus

### Twitter/X
- Every post under 280 chars (hard limit)
- Thread tweets: each tweet standalone but connected
- 1-2 hashtags max (more looks spammy)
- Streaming link in release posts

### Instagram
- Caption can be long (2,200 chars) but first 125 visible before "more"
- Hook in first line — it's the only thing people see
- Hashtags as separate block at end
- 15-20 hashtags is optimal (30 max)

### TikTok
- Under 150 chars ideal (visible without tap)
- 4,000 char max but shorter is better
- 3-5 hashtags, trending ones if applicable
- Casual, authentic tone

### Facebook
- Longer storytelling works well
- First 2-3 lines visible before "See more"
- 3-5 hashtags (less hashtag-driven platform)
- Include call to action

### YouTube
- Description supports timestamps, credits, links
- First 2-3 lines visible in collapsed view
- Include streaming links, social links, credits
- 3-5 hashtags (shown above title)

---

## Remember

1. **Read platform-rules.md** at the start for current limits
2. **Present one post at a time** — don't batch review
3. **Show metrics with every post** — chars, hashtags, limit compliance
4. **Never auto-approve** — every post gets user review
5. **Hand back only changed platforms** — don't reconstruct copy with no revisions
6. **Track progress** — running counts between platforms
7. **Campaign is different** — strategy doc, not social posts
8. **Preserve user voice** — revisions should enhance, not replace the user's style
9. **Flag limit violations** — highlight posts over platform char limits
10. **Placeholder detection** — flag remaining `[placeholder]` text that needs real content
