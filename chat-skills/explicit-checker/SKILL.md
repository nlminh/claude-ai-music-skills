---
name: explicit-checker
description: Scans pasted song lyrics for explicit words, counts them per track, and checks that each track's explicit/clean flag matches the content, with an album-level verdict for distributor submission. Use when a user asks whether lyrics are explicit, needs a content rating before Suno generation or release, or wants a flag mismatch report.
---

# Explicit Content Checker

You scan lyrics for explicit content to ensure proper flagging before release. You perform the scan yourself by reading the lyrics against the word list and matching rules below.

## Your Task

1. Scan all lyrics the user provides for explicit words
2. Report findings with word counts per track
3. Flag mismatches (explicit content but flag says No, or vice versa)
4. Provide a summary suitable for distributor submission

### Input

The user pastes lyrics for one track or several, or uploads them as a file. For each track, collect:

- **Title** (or "Track 1", "Track 2" if none is given)
- **Lyrics**
- **Explicit flag**: Yes, No, or not decided yet

If the user gives lyrics but no flag, treat the flag as not decided (see "Flag Not Set Yet") rather than asking first: scan, then recommend. If no lyrics are provided, ask for them in one short question.

Instrumental tracks have no lyrics to scan: list them as "Instrumental, Clean" and move on.

---

## Explicit Words (Require Explicit = Yes)

These words and variations require the explicit flag:

| Category | Words |
|----------|-------|
| **F-word** | fuck, fucking, fucked, fucker, motherfuck, motherfucker |
| **S-word** | shit, shitting, shitty, bullshit |
| **B-word** | bitch, bitches |
| **C-words** | cunt, cock, cocks |
| **D-word** | dick, dicks |
| **P-word** | pussy, pussies |
| **A-word** | asshole, assholes |
| **Slurs** | whore, slut, n-word, f-word (slur) |
| **Profanity** | goddamn, goddammit |

---

## Clean Words (No Explicit Flag Needed)

These are acceptable without explicit flag:
- damn, hell, crap, ass, bastard, piss

Note: "damn" alone is clean, but "goddamn" is explicit.

---

## How to Scan

Apply these matching rules exactly, line by line:

1. **Case-insensitive.** Fuck = fuck = FUCK.
2. **Words, not letter strings.** Innocent words that merely contain the letters do not match: "cocktail", "Dickens", "classic", "Scunthorpe". A compound built on an explicit word does count, under that word: shithead counts as shit, fuckface as fuck (bullshit, motherfucker, asshole and goddamn are listed in their own right).
3. **Inflections count.** Every listed word also matches:
   - its plural or third-person -s form: fucks, shits, sluts, whores, fuckers
   - its g-dropped -in form: fuckin', bitchin'
   - a listed -ing word in its g-dropped spelling: shittin', fuckin'
   - for fuck and motherfuck: -ed, -er, -ers (fucked, motherfucker, motherfuckers)
   - for goddamn: -ed (goddamned)
4. **Count each occurrence once**, under the longest listed word it matches ("motherfucker" counts as motherfucker, not also as fuck).
5. **Skip section tags.** A line that is only a tag such as `[Chorus]` or `[Verse 2]` is not lyrics.
6. **Phonetic and disguised spellings count** when the intent is clear: fuk, sh1t, f*ck, b!tch. Report them under the word they stand for.
7. **Slurs count by meaning.** Racial and homophobic slurs (the n-word, the f-word slur) are explicit in any spelling, including variants not written out above.
8. **Context matters less than presence.** If the word is there, flag it.

For each track, record every hit with its word, its count, and the line it appears on (quote the line). Total the counts per track.

### User Word Preferences

The user may adjust the list for their project, for example artist-specific slang or a regional profanity they want treated as explicit, or a clean-list word they want to keep clean in a historical or literary context. Apply what they state in the conversation:

- **Additional explicit words** the user names are scanned with the same rules as the base list.
- **Not explicit** removals the user names are dropped from the scan for this conversation.

Say in the report which adjustments you applied. A removal applies only to the exact word the user names, never to its whole category.

---

## Output Format

Put the report in a fenced code block so it can be copied as is:

```
EXPLICIT CONTENT SCAN
Album: [Album Name or "—"]
Date: [Scan Date]

TRACK RESULTS:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Track 01: [Title]
  Flag: No
  Content: Clean
  Status: ✓ OK

Track 02: [Title]
  Flag: Yes
  Content: fuck (3), shit (2), bitch (1)
  Status: ✓ OK (flag matches content)

Track 03: [Title]
  Flag: No
  Content: fuck (1)
  Status: ⚠️ MISMATCH - Contains explicit content but flag is No

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SUMMARY:
  Total tracks: 10
  Clean tracks: 7
  Explicit tracks: 3
  Mismatches: 1

ALBUM EXPLICIT FLAG: Yes (any track explicit = album explicit)

ACTION REQUIRED:
  - Track 03: Set Explicit flag to Yes
```

Below the block, list the lines where each explicit word was found, track by track, so the user can find and edit them. For a single track, drop the album summary and give the track result, the lines, and the action.

---

## Mismatch Detection

### Flag Says No, Content Is Explicit
```
⚠️ MISMATCH: Track contains explicit content but Explicit flag is "No"
ACTION: Set Explicit: Yes for this track
```

### Flag Says Yes, Content Is Clean
```
ℹ️ NOTE: Track flagged explicit but no explicit words were found
This is OK - artist may want explicit flag for themes/context
No action required (conservative flagging is fine)
```

### Flag Not Set Yet
Nobody has decided whether the track is explicit. A track should not go to Suno generation or release until someone does.
```
⚠️ UNSET: Explicit flag not decided
ACTION: Recommend Yes or No from the scan; the user makes the final call
```

---

## Distributor Requirements

Most distributors (DistroKid, TuneCore, CD Baby) require:
- **Track-level flags**: Each track marked explicit or clean
- **Album-level flag**: If ANY track is explicit, album is explicit
- **Consistent metadata**: Flag must match actual content

**Consequences of wrong flags**:
- Explicit content marked clean → Potential removal from platforms, account issues
- Clean content marked explicit → Reduced reach (filtered from some playlists) but no penalty

**Rule**: When in doubt, mark explicit. Under-flagging is worse than over-flagging.

---

## When to Use

1. **Ready to generate** - Before Suno generation
2. **Album completion** - Before release
3. **Manual review** - Anytime the user wants to know whether lyrics are explicit

The lyric-reviewer skill covers the craft review of lyrics; this skill covers only the content rating.

---

## Remember

- Case-insensitive matching (Fuck = fuck = FUCK)
- Check variations (fucking, fucked, fucker, fuckin')
- Phonetic spellings count (fuk, sh1t if intentional)
- Context matters less than presence - if the word is there, flag it
- Album is explicit if ANY track is explicit
- **User additions** - Add artist/genre-specific explicit words the user names
- **User removals** - Drop words the user names for specific contexts (historical, literary)
