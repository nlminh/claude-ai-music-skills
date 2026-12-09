# Suno Best Practices for Mixing

The parts of the Suno best-practices guide that matter when mixing Suno output: what the audio
looks like, how stems are extracted, known weak spots, loudness before mastering, and the rules on
downloads and the watermark. For prompting and generation, see the suno-engineer skill.

---

## What Suno Output Sounds Like

- **Format**: 44.1 kHz output with a full, balanced mix (Create page). Suno Studio exports are
  32-bit float / 48 kHz.
- **Genre-dependent quality**: rock, metal, grunge, blues-rock and alt-country are the weakest
  (vocals drift to a generic or artifact-laden timbre, reported independently by several testers,
  including a professional mixer), while pop, drum & bass and UK garage were praised. `v6-wild` is
  the better first pass on the weak genres, then Cover the keeper on `v6`.
- **Stereo image**: two testers report a narrower stereo image than they expected on v6.
- **Muffled after ~2:30**: several users report the mix going muffled after roughly 2:30 when
  generated without **Max Mode** (Suno: "Uses more compute to maximize consistency throughout the
  song. Costs 2x credits per song."). Suno recommends Max Mode for songs longer than two minutes.
  This is a generation fix, not a mix fix: regenerate with Max Mode on.

## Known Limitations

- Heavy electric guitars can sound "dirty" or blend together
- Acoustic nuance not always captured perfectly
- Niche subgenres (metalcore, extreme styles) may miss hallmarks
- Extreme cross-style fusions → muddy results
- Quality may degrade past 6-7 minutes
- Heavy genres (metal, hardcore, blues-rock) remain the weakest; v6-wild is the better first pass,
  then Cover on v6.
- Rock/metal vocals drift toward a generic post-grunge timbre; try v6-wild, then Cover on v6, or a
  Custom Model

---

## Stem Extraction

Suno's stem separation was overhauled in June 2026 into **three selectable modes**. Suno's own
materials describe the new pipeline as "listening to" the finished track and regenerating each stem
from scratch with its latest model, rather than slicing the mix apart by frequency; the company
frames this as why pulls sound cleaner than the old approach. That claim is Suno's own and hasn't
been independently verified; some independent write-ups instead describe **Auto Split**
specifically as classic frequency/spectral-mask separation, with the regenerative framing applying
most clearly to **Advanced Split**.

In practice, stems pulled via **Auto Split** (the mode most people reach for) still show behavior
consistent with post-hoc source separation performed on the rendered stereo mix: bleed/crosstalk
between stems, reverb embedded and shared across multiple stems, and separation artifacts. Auto
Split also returns a file for every one of the 12 stem categories even when the source has none of
that content: expect a near-silent (~-55 dBFS) placeholder stem, not an omission. Plan mix polish
around these observed behaviors, not around an assumption that "generative" means artifact-free or
independently synthesized.

### Split Modes

| Mode | What it does | Output |
|------|--------------|--------|
| **Auto Split** | The classic model: splits a song into 12 stem categories at once | 12 stems |
| **Split from Mix** | Pulls one chosen instrument or voice out of the mix | 2 stems: the target, and everything-else-without-it |
| **Advanced Split** | Extracts one specific instrument chosen from a list of ~100 (drum kit to didgeridoo) | 1 targeted stem *(Premier; per-extraction credit cost)* |

**Auto Split, the 12 stems:**
```
Vocals, Backing Vocals, Drums, Bass, Guitar,
Keyboard, Strings, Brass, Woodwinds,
Percussion, Synth, FX/Other
```

### Extraction Workflow

1. Click **More Actions (...)** on any clip
2. Hover over **Get Stems**
3. Choose your split mode: **Auto Split** (all 12), **Split from Mix** (one target + the rest), or
   **Advanced Split** (one instrument from ~100)
4. Import into DAW

### Cleaner Single-Stem Pulls

For an isolated vocal or instrument, **Split from Mix** targeting that part is usually cleaner in
one pass than the old carve-and-repeat trick. If a stem still bleeds (a real possibility even with
the new pipeline, see above), run extraction again on the extracted stem.

> **Tier note:** Advanced Split is Premier-tier with a per-extraction credit cost (exact costs
> vary; check Suno's current pricing). Auto Split / Split from Mix availability follows your plan.

---

## Suno Studio (Premier Plan)

Suno Studio is a generative audio workstation with a multitrack editor, stem controls (generate,
separate and manipulate individual tracks), MIDI export, audio upload and pitch transpose (±12
semitones without regenerating).

**Reported (launch week)**: asking Studio to "regenerate section" produced garbled or
invented-language vocals for two creators; generating a single instrument no longer adds extra
parts (an improvement); one creator saw an imported-keys timing offset on multitrack export.
Verify Studio output by ear before exporting.

---

## Suno Output Loudness (Pre-Mastering)

These are typical loudness levels Suno generates, **not** final mastering targets. For streaming
platform delivery, master all tracks to **-14 LUFS / -1.0 dBTP** regardless of genre (see the
mastering-engineer skill).

| Genre | Typical Suno Output |
|-------|---------------------|
| Pop/EDM | -9 to -7 LUFS |
| Lo-Fi | -12 to -11 LUFS |
| Podcast/Spoken | -16 to -14 LUFS |

---

## Fixing Mix Problems at the Prompt

Some mix problems are cheaper to fix by regenerating with a mix hint in the prompt than by
processing. These hints go in the Suno prompt (the suno-engineer skill builds full prompts):

| Problem | Prompt hint |
|---------|-------------|
| Vocal too buried | Add: "lead vocal 1–2 dB louder than band" |
| Mix feels flat | Add: "bus compression 2–3 dB, slow attack/fast release" |
| Arrangement too busy | Specify rests: "verse 2: bass rests for 4 bars" |

**Mix tags** for the prompt: punchy, wide stereo, vintage, modern, lo-fi, crisp, warm, bright,
deep, spacious.

---

## Downloads, Rights and the Watermark (Terms effective September 3, 2026)

- **Watermark and fingerprint**: the watermark is embedded in the audio itself, not just metadata
  (reported live by users), and outputs are fingerprinted; the Terms forbid removing, altering or
  circumventing either. Tools advertised as "watermark removers" violate the Terms. Mix polish
  never touches the watermark.
- **Commercial use** requires a permitted download on a paid plan (Pro 20 / Premier 60 per month;
  Studio exports uncapped). Free plan: personal, non-commercial use only.
- **Action item**: download the WAV of every keeper while the monthly allowance is open. One song
  is one download, stems included.
