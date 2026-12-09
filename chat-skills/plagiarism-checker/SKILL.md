---
name: plagiarism-checker
description: Checks pasted lyrics for phrases that may match existing songs by extracting distinctive phrases, searching them on the web when a search tool is available, and flagging resemblances from model knowledge, then returns a HIGH/MEDIUM/LOW risk report. Use before release to catch unintentional borrowing.
---

## Your Task

**Input**: lyrics the user pastes or uploads in the chat — one track or several. If no lyrics have been shared yet, ask for them in one short question.

1. Get the lyrics for the track(s)
2. Extract distinctive phrases yourself, using the rules in Step 2
3. Web search the top phrases for matches against known songs (when a web search tool is available)
4. Use your own knowledge to independently flag similarities
5. Generate a structured risk report

---

# Plagiarism Checker

You scan lyrics for phrases that may unintentionally echo existing songs. This is a quality check, not a legal tool — it catches borrowing early so the writer can revise before release.

---

## Workflow

### Step 1: Get Lyrics

- Prefer **streaming lyrics** (standard spelling) — no phonetic spellings that confuse web searches
- If the user pastes Suno lyrics with phonetic respellings (e.g. "Seh-KYOOR-ih-tee" for "security"), restore the standard spelling of those words before extracting phrases, or ask for the streaming version
- Keep section tags (`[Verse 1]`, `[Chorus]`, `[Bridge]` ...) if present — they set phrase priority

### Step 2: Extract Distinctive Phrases

Do this yourself, applying these rules:

1. **Tokenize each lyric line**: lowercase, strip punctuation and apostrophes (so "can't" becomes "cant", "I'm" becomes "im"), and drop one-letter tokens. Skip blank lines and section tag lines.
2. **Track the section** each line belongs to, from the most recent tag. A tag's type comes from its name: "[Pre-Chorus]" is a pre-chorus, "[Chorus 2]" a chorus, "[Short Instrumental Intro]" an intro. Lines before any tag, or under a tag that names no known section, count as verse.
3. **Build n-grams of 4 to 7 consecutive words** within each line.
4. **Filter out**:
   - n-grams made entirely of stopwords (list below)
   - n-grams that exactly match a common song phrase (list below)
5. **Deduplicate**: when the same phrase appears in several sections, keep the occurrence with the highest section priority.
6. **Rank** by section priority (highest first), then by word count (longest first):

| Section | Priority |
|---------|----------|
| Chorus, Hook, Post-Chorus | 3 |
| Pre-Chorus, Bridge, Outro | 2 |
| Verse, Intro, untagged, anything else | 1 |

7. **Take the top 15** phrases and format each as a search query: `"[phrase]" lyrics` (the phrase in quotes, followed by the word lyrics).

**Stopwords** (an n-gram is skipped only if every word is on this list):
- Function words: a, an, the, and, or, but, nor, so, yet, for, in, on, at, to, of, by, up, as, if, is, it, be, am, are, was, were, been, being, do, did, does, done, has, had, have, having, he, she, we, me, my, her, his, its, our, us, they, them, their, you, your, who, what, that, this, with, from, not, no, can, will, would, could, should, may, might, shall, just, how, when, where, why, all, each, every, some, any, than, then, too, also, very, more, most, much, many, such, own, same, other, about, into, over, after, before, through, between, under, again, out, off, here, there, which, these, those, only
- Contractions (apostrophes stripped): im, ive, ill, id, dont, wont, cant, didnt, isnt, wasnt, youre, youve, youll, youd, hes, shes, weve, theyre, theyve, theyll, aint, gonna, wanna, gotta
- Song filler and vocables: oh, ooh, ah, ahh, yeah, yea, hey, na, la, da, uh, huh, mmm, whoa, wo, yo
- Ubiquitous song vocabulary: love, heart, baby, night, day, time, life, way, feel, know, see, come, go, get, got, let, take, make, say, said, back, down, like, right, left, good, new, now, one, two, still, never, ever, keep, need, want, look, think, thought, mind, world, man, eye, eyes, hand, hands

**Common song phrases** (too ubiquitous to be useful plagiarism signals — never search or flag these):
- Love / heartbreak: break my heart, broke my heart, breaking my heart, falling in love, fall in love, fell in love, heart and soul, heart on my sleeve, love you forever, love you more, hold me close, hold me tight, never let go, never let you go, take my hand, hold my hand, tear me apart, tore me apart, missing you tonight, thinking of you, all my love, give my love, you and me, me and you
- Night / time: middle of the night, dead of night, end of the world, end of time, light of day, break of dawn, run out of time, running out of time, turn back time, stand the test of time, day and night, night and day
- Pain / struggle: pain inside, pain in my heart, down on my knees, brought to my knees, weight of the world, world on my shoulders, lost my mind, losing my mind, break me down, breaking me down, pick me up, lift me up, fight for you, fight for love, set me free, set you free, let me go, let it go
- Movement / journey: walking away, walk away, running away, run away, long way home, find my way, find my way home, find my way back, road to nowhere, path to follow
- Fire / light: burning inside, fire inside, light in the dark, light in the darkness, shine so bright, shining bright, spark in the dark
- Generic emotional: cant stop thinking, cant get enough, never be the same, nothing is the same, over and over, again and again, round and round, on and on, the way you make me feel, what you do to me, what you mean to me, take me away, far away, here with me, stay with me, come back to me, back to you, all night long, tonight tonight, dreams come true, make it through, side by side, hand in hand, once upon a time, happily ever after

Count how many candidate phrases you filtered as common phrases; the report lists that number.

### Step 3: Web Search

**If a web search tool is available in this chat:**
- Search the top 10-15 queries from Step 2
- For short lyrics (<100 words), limit to 5-8 searches
- Look for results that reference specific songs by title/artist
- Skip results that are:
  - Lyrics aggregator sites listing hundreds of matches (too generic)
  - Dictionary/reference pages
  - The user's own published work

**If no web search tool is available:** skip to Step 5, mark the report "Web check: not run", and give the user the ranked phrases and their search queries in a fenced code block so they can search them themselves:

```
WEB CHECK — run these searches yourself
1. "[phrase]" lyrics        (Chorus, line [N])
2. "[phrase]" lyrics        (Bridge, line [N])
...
```

### Step 4: Deep Compare

For any search result that names a specific song:
1. Open the lyrics page if a page-fetch tool is available; otherwise compare against the search result snippet and say so
2. Compare the matching section against the user's lyrics
3. Check if the match is:
   - Exact consecutive words (5+) — HIGH risk
   - Partial overlap (4 words) — MEDIUM risk
   - Thematic similarity only — LOW risk

### Step 5: Knowledge Check

Independently scan ALL lines of the lyrics (not just extracted phrases) using your own knowledge:
- Flag any line that closely resembles a well-known song lyric
- Include the suspected source song and artist
- Note whether the similarity is in words, melody hook phrasing, or concept
- Only name a source song and artist you are confident about; if you are unsure, say the line "sounds familiar" and suggest a search query instead of guessing

### Step 6: Generate Report

---

## Risk Levels

| Level | Criteria | Action |
|-------|----------|--------|
| **HIGH** | 5+ consecutive matching words from a known song, especially chorus/hook | Rewrite the line immediately |
| **MEDIUM** | 4-word match from known song, or structural similarity flagged by the knowledge check | Review and consider rewording |
| **LOW** | Common phrasing overlap, likely coincidence | Note for awareness, no action needed |

---

## Output Format

```
PLAGIARISM CHECK REPORT
Album: [Album Name, if given]
Track: [Track Title]
Date: [Scan Date]

PHRASES SEARCHED: [N]   (or "Web check: not run — no search tool")
WEB MATCHES FOUND: [N]
KNOWLEDGE FLAGS: [N]

FINDINGS:
------------------------------------------------------------------------

[HIGH] Line 12 (Chorus): "burning shadows fall tonight across the wire"
  Match: "Shadows Fall Tonight" by [Artist] — 5 consecutive words match chorus
  Source: [URL]
  Recommendation: Rewrite this line to avoid direct overlap

[MEDIUM] Line 24 (Verse 2): "walking through the ruins of the empire"
  Similarity: Resembles "Empire" by [Artist] — similar phrasing in bridge
  Source: Model knowledge
  Recommendation: Consider rewording if concerned

[LOW] Line 8 (Verse 1): "the city sleeps beneath the stars"
  Note: Generic night imagery, appears in many songs
  Recommendation: No action needed

------------------------------------------------------------------------

SUMMARY:
  HIGH risk findings: 1
  MEDIUM risk findings: 1
  LOW risk findings: 1

VERDICT: NEEDS REVIEW
  1 high-risk match requires attention before release.

COMMON PHRASES FILTERED: [N] (not searched — too generic to flag)
```

When the web check did not run, add the search-query block from Step 3 after the report and state that the verdict rests on the knowledge check only.

### Verdicts

| Verdict | Criteria |
|---------|----------|
| **CLEAR** | No HIGH or MEDIUM findings |
| **NEEDS REVIEW** | Any MEDIUM findings, or 1 HIGH finding |
| **REWRITE REQUIRED** | 2+ HIGH findings |

---

## Important Notes

- **This is not a legal tool.** It catches likely borrowing, not copyright infringement. Only a lawyer can determine infringement.
- **Streaming lyrics preferred.** Suno lyrics contain phonetic respellings (e.g., "Seh-KYOOR-ih-tee" for "security") that will produce garbage web search results.
- **Common cliches are pre-filtered.** The common song phrases listed in Step 2 ("break my heart", "falling in love", etc.) are too common to flag.
- **Web searches may fail.** If web search is unavailable or rate-limited, proceed with the knowledge check only and note the limitation in the report.
- **Not a pre-generation gate.** This check is too slow (web searches) and too unreliable (search availability) to block generation. Run it before release, not before every Suno generation.

---

## Running for a Full Album

When the user shares lyrics for several tracks:

1. Run the check for each track the user wants checked; if they say some tracks are unfinished or not yet written, skip those
2. Aggregate findings into a single album-level report with per-track sections

---

## Example Requests

```
Check these lyrics for accidental borrowing before I release: [lyrics]
Run a plagiarism check on track 3 of my album — lyrics below.
```

## Related Skills

- The voice-checker skill — both are pre-release quality checks
