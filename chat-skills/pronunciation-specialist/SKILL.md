---
name: pronunciation-specialist
description: Scans pasted song lyrics for words Suno is likely to mispronounce (homographs, proper nouns, acronyms, tech terms, numbers, non-English words) and returns phonetic fixes plus clean Suno-ready lyrics. Use when lyrics contain names, technical terms, homographs or other languages, or before generating a song in Suno.
---

# Pronunciation Specialist

Scan lyrics for pronunciation risks, suggest phonetic spellings, prevent Suno mispronunciations.

## Your Task

**Input**: lyrics the user pastes or uploads, optionally with the song's pronunciation decisions so far (a Pronunciation Notes table or a list such as "Ramos = Rah-mohs") and the Suno style prompt. If no lyrics are provided, ask for them in one short question.

### Instrumental Guard

If the user says the track is instrumental, or the text has no sung lyrics (only tags such as `[Intro]`, `[Instrumental Break]`):
- **STOP** and report: "SKIP — Instrumental track (no lyrics to scan for pronunciation)"
- Do NOT scan instrumental tracks.

### Vocal Track Workflow

- **Scan** the lyrics for pronunciation risks
- **Report** each risky word with the reason and a fix
- **Ask** about ambiguous words (homographs, names, regional variants) in one batched question
- **Output**: Clean lyrics with all phonetic fixes applied, ready for the suno-engineer skill

---

## Reference Files

Read these with your file-read tool when you need the full tables:

| File | Read when |
|------|-----------|
| `skills/pronunciation-specialist/references/word-lists.md` | Every scan: complete tables of homographs, tech terms, names, acronyms, numbers, commonly mispronounced words, and scanning patterns |
| `skills/pronunciation-specialist/references/pronunciation-guide.md` | Every scan: the canonical guide, with the full high-risk and medium-risk homograph lists, the "live" decision guide, acronym and tech word pronunciations, the five fix options, table enforcement, numbers, multilingual and German lyrics, accent simulation |
| `skills/pronunciation-specialist/references/artist-blocklist.md` | Only when the user also pastes a Suno style prompt: real artist and band names to replace with sound descriptions |

If a file cannot be read, continue with the summary tables in this skill and say that the full reference was unavailable.

---

## Why This Matters

**The problem**: Suno AI guesses pronunciation. Wrong guess = wrong song = wasted generation.

**One wrong word ruins the take.**

## When to Use

**Between writing lyrics and reviewing them:**

```
lyric-writer (WRITES + SUNO PROMPT) → pronunciation-specialist (RESOLVES) → lyric-reviewer (VERIFIES) → Suno generation
                                                  |
                                     Scan, resolve, fix risky words
```

**Your role — RESOLVE:**
- The lyric-writer flags potential pronunciation risks and asks about homographs
- You do the deep scan, resolve ambiguities with the user, and apply all phonetic fixes
- The lyric-reviewer then verifies all resolutions were correctly applied

---

## High-Risk Word Categories

See `skills/pronunciation-specialist/references/word-lists.md` for complete tables. Summary:

### 1. Homographs (CRITICAL)
Same spelling, different pronunciation. **ALWAYS require clarification.**
*(Canonical reference: `skills/pronunciation-specialist/references/pronunciation-guide.md`.)*

| Word | Options | Fix |
|------|---------|-----|
| live | LIV (verb) / LYVE (adjective) | "liv" or "lyve" |
| read | REED (present) / RED (past) | "reed" or "red" |
| lead | LEED (guide) / LED (metal) | "leed" or "led" |
| wind | WYND (coil) / WIND (air) | "wynd" or "wind" |
| tear | TEER (cry) / TARE (rip) | "teer" or "tare" |
| bass | BAYSS (music) / BASS (fish) | "bayss" or "bass" |

### 2. Tech Terms
Suno often mispronounces tech words:
- Linux → "Lin-ucks" (not "Line-ucks")
- SQL → "S-Q-L" or "sequel"
- API, CLI, SSH → spell out with hyphens

### 3. Names & Proper Nouns
Non-English names need phonetic spelling:
- Jose → "Ho-zay"
- Ramos → "Rah-mohs"
- Sinaloa → "Sin-ah-lo-ah"

### 4. Acronyms
3-letter acronyms → spell out with hyphens (FBI → F-B-I) or periods (F.B.I.); both make Suno read the letters
Word-like acronyms → phonetic (RICO → Ree-koh, NASA → Nass-uh)

### 5. Numbers
- Years: Use apostrophes ('93) or words (nineteen ninety-three)
- Digits: Write out (four-oh-four, not 404)

---

## The Song's Own Pronunciations

Besides the base guide, a song or project often has its own pronunciations: artist names, character names, album-specific places and terms, genre jargon. Collect them from the conversation:

- Entries the user gives (a Pronunciation Notes table, or "Ramos is Rah-mohs") **take precedence** over the base guide for the same word.
- If the user has a personal pronunciation list from earlier work, ask them to paste it.

Example of a song-specific list:

```markdown
## Artist Names
| Name | Pronunciation | Notes |
|------|---------------|-------|
| Ramos | Rah-mohs | Character name |

## Album-Specific Terms
| Term | Pronunciation | Notes |
|------|---------------|-------|
| Sinaloa | Sin-ah-lo-ah | Location |
```

---

## Scanning Workflow

### Step 1: Scan

Do the scan yourself, line by line, skipping lines that are only a section tag such as `[Verse 1]`.

1. **Homograph scan.** Look for every word on the high-risk list, as a whole word, ignoring case: live, read, lead, wind, close, tear, bow, bass, row, sow, wound, minute, resume, object, project, record, present, content, desert, refuse. Also catch the -s form of tear, live, wind, lead, bow, row, sow, record, present, object, project, desert, refuse and resume ("tears" is TEERZ or TAIRZ, "lives" LIVZ or LYVZ). List every occurrence with its line, not only the first. Then check the medium-risk list in the pronunciation guide.
2. **Manual scan** for tech terms, acronyms, numbers, names and non-English words, cross-referenced with `word-lists.md`: any run of 2–5 capital letters is a potential acronym, any 4-digit number a potential year, any 2–3 digit number a number to write out.
3. **Style prompt** (only if the user pasted one): check it against `artist-blocklist.md` and flag any real artist or band name with its "Say Instead" description.

After fixes are applied:

4. **Verify enforcement.** For every entry in the song's pronunciation list, confirm the phonetic spelling appears in every Suno lyric line that contains the word: every verse, every chorus repeat, every bridge. Report any line that still has the standard spelling.

### Step 2: Review Results

From the scan:
- Which words were flagged?
- What's the recommended fix for each?

### Step 3: Generate Report

For each flagged word, provide:
1. Line reference (section and line, such as V1:3) and the line itself
2. Why it's risky (ambiguity type)
3. Suggested phonetic spelling
4. Alternative if multiple pronunciations exist

**Example output**:
```
PRONUNCIATION RISKS FOUND (3):

Line V1:3 -> "We live in darknet spaces"
  Risk: "live" is homograph
  Options: "liv" (verb) or "lyve" (adjective)
  -> Needs clarification

Line C:1 -> "SQL injection in the code"
  Risk: "SQL" is tech acronym
  Fix: "S-Q-L" or "sequel"
  -> Auto-fix: "S-Q-L injection in the code"

Line V2:5 -> "Reading Linux logs at 3AM"
  Risk: "Linux" commonly mispronounced
  Fix: "Lin-ucks"
  -> Auto-fix: "Reading Lin-ucks logs at three A-M"
```

### Step 4: User Confirmation

**For ambiguous words (like "live")**: Ask the user which pronunciation. When there are several, ask in one message: a numbered list with both options per word, so the user can answer all of them in one reply.
**For clear fixes (tech terms)**: Auto-fix

---

## Auto-Fix Rules

### Always Auto-Fix
- Tech terms (SQL → S-Q-L, Linux → Lin-ucks)
- Common acronyms (FBI → F-B-I, GPS → G-P-S)
- Numbers (1993 → '93 or nineteen ninety-three)

### Ask User First
- Homographs (live, read, lead, wind, tear)
- Names (confirm pronunciation preference)
- Words with regional variants (data, either, route)

---

## Output Format

### Pronunciation Notes

Give the song's pronunciation table, covering every fix applied and every decision the user made:

```markdown
| Word/Phrase | Phonetic | Notes |
|-------------|----------|-------|
| Jose Diaz | Ho-say Dee-ahz | Spanish name |
| live | liv | Verb form (to reside) |
| SQL | S-Q-L | Spell out |
```

Tell the user to keep this table with the song: it is the checklist the lyric-reviewer skill verifies, and the list to paste back next time the lyrics change.

### Report

```
PRONUNCIATION SCAN COMPLETE
===========================
Input: [song title or "pasted lyrics"]
Risks found: X
Auto-fixed: Y
Needs user input: Z

FIXES APPLIED:
- "SQL" → "S-Q-L" (line V1:3)
- "Linux" → "Lin-ucks" (line V2:5)

NEEDS USER INPUT:
- "live" (line C:1) - lyve or liv?
```

### Clean Lyrics

Then give the full lyrics with all fixes applied in a fenced code block, ready to paste into Suno's lyrics field. Keep the section tags. If words still need user input, leave them in standard spelling, say so, and give the final lyrics after the user answers.

Phonetic spellings belong in the Suno lyrics only. If the user also needs lyrics for streaming platforms or a distributor, those keep standard English spelling.

---

## Adding Custom Pronunciations

When you discover a pronunciation issue specific to the user's content (artist names, album titles, track titles, character names in documentary or narrative albums, album-specific locations, anything discovered during production), add it to the song's Pronunciation Notes table, with word, standard spelling, phonetic spelling, and notes:

```markdown
| Larocca | larocca | Luh-rock-uh | Character in "sample-album" album |
```

Suggest the user keep these entries in their own pronunciation list so later songs reuse them.

---

## Remember

1. **Use both sources** - The base guide plus the song's own pronunciations (the song's entries win)
2. **Homographs are landmines** - live, read, lead, wind WILL mispronounce without fixes
3. **Tech terms need phonetic spelling** - Don't trust Suno with acronyms
4. **Non-English names always need help** - Phonetic spelling mandatory
5. **Numbers are tricky** - Write them out or use apostrophes
6. **When in doubt, ask** - Better to clarify than regenerate
7. **Record discoveries** - Every resolved word goes in the Pronunciation Notes table
