# Spec-Driven AI Music Development (AI音楽 仕様駆動開発)

[日本語](README.md) | [English](README.en.md)

An engineering-oriented approach to music production and acoustic verification using **Google Flow Music (Lyria 4)**. Instead of relying on trial-and-error prompting, this repository treats musical composition as a structured software engineering workflow: **Requirements Definition → Architecture & Prompt Specification → Binary Build (48kHz Stereo WAV) → DSP/MIDI Reverse Engineering → Hardware Reference Verification**.

## 1. System Architecture & Production Pipeline

### 1.1 Software & Cloud Environment

* **Generation Engine:** Google Flow Music (`Lyria 4`) — Browser-based planning & audio synthesis (`48kHz` Stereo Linear PCM WAV)

* **Development & Sync:** Android Smartphone Browser (Field Ideation & Spec Execution) $\leftrightarrow$ Windows 11 PC (`PC-HM750PAW`) via Google Account Cloud Sync

* **MIDI Transcription & Score Analysis:**

  * **Basic Pitch (Spotify):** Client-side neural polyphonic audio-to-MIDI transcription (`WAV` $\rightarrow$ `SMF`)

  * **Sekaiju (世界樹 v8.3):** Open-source MIDI sequencer for piano-roll inspection, staff notation rendering, and GM instrument assignment

### 1.2 Reference Audio Hardware Chain (Bit-Perfect Verification)

To evaluate harmonic balance, stereo imaging, and dynamic range without OS resampling or DSP coloration:

```
[Windows 11 PC (PC-HM750PAW)]
   │  Format: Linear PCM (100% OS/App Volume, No DSP Enhancements)
   ▼  HDMI Digital Output
[AV Amplifier: SONY STR-DN2030]
   │  Mode: 2CH DIRECT (Pure Stereo Bypass)
   ▼  Speaker Output
[Reference Speakers: SONY SS-CS5]

```

*(Note: Direct PC-to-STR-DN2030 HDMI connection supports up to 24-bit/192kHz LPCM, avoiding TV ARC pass-through limits of 16-bit/48kHz.)*

## 2. Track Specifications

### Track 01: *Shinjuku Twilight* (`Spec v1.0`)

#### Overview & Metadata

* **Title:** *Shinjuku Twilight*

* **Genre / Mood:** Urban Night Jazz / City Pop, Mellow & Nostalgic

* **Duration:** `03:13`

* **Format:** `48kHz` Stereo WAV

* **Build Variations:**

  * **`v1.0-inst` (Instrumental):** Saxophone Quartet (Soprano, Alto, Tenor, Baritone)

  * **`v1.1-vocal` (Vocal Arrangement):** Lead Vocal + Jazz Backing Ensemble

#### Acoustic & Instrumentation Specification

* **Ensemble Architecture:** 4-part homogeneous single-reed woodwind harmony (Soprano, Alto, Tenor, Baritone Saxophones).

* **Harmonic Characteristics:** Dense jazz voicings utilizing tension chords and overlapping even/odd harmonics ($2f_0, 3f_0, 4f_0, \dots$), creating a warm, blended woodwind texture reminiscent of a clarinet/sax ensemble in softer passages.

#### DSP & MIDI Analysis Notes (`Basic Pitch` $\rightarrow$ `Sekaiju`)

* **Observation:** Polyphonic transcription accurately captures the overall chord progression and upper melody contour as a grand staff (piano/organ score format).

* **Technical Challenge (Harmonic Overlap):** Because all four instruments share similar reed timbre and overlapping overtone frequencies, fundamental frequencies ($f_0$) of upper voices frequently collide with $2f_0$ or $3f_0$ harmonics of the baritone/tenor basslines. Separating a single-track polyphonic MIDI output into four playable single-note transposing part scores ($B\flat$ / $E\flat$) requires manual voicing separation or dedicated source-separation preprocessing.

### Track 02: *Summer Breeze on Route 134* (`Spec v2.0`)

#### Overview & Metadata

* **Title:** *Summer Breeze on Route 134* (Working Title: *Coastal Sunset '85*)

* **Genre / Mood:** 1980s Japanese City Pop / AOR Ballad, Bright, Uplifting & Nostalgic Summer Seaside

* **Tempo / Time Signature:** `84 BPM` / 4/4

* **Format:** Instrumental Only (`48kHz` Stereo WAV)

#### Acoustic & Instrumentation Specification (Heterogeneous Separation Design)

Designed specifically to improve instrument localization and frequency separation compared to `Spec v1.0`:

* **Lead Melody (Center):** **Tenor Saxophone** — Expressive, warm, vocal-like phrasing with rich breathy tone, metallic reed resonance, and smooth vibrato.

* **Harmonic Backing (Stereo Wide):** **Acoustic Piano & Electric Piano (Rhodes-style)** — Sparkling chord voicings and bright arpeggios.

* **Rhythm & Percussion (Tight / Crisp):** **Summer Percussion** — Congas, shakers, wind chimes, and light rimshots (avoiding heavy rock drum kits to preserve airy dynamics).

* **Low-End Foundation (Bottom):** **Soft Fretless / Electric Bass** — Warm, rounded bassline supporting the piano without masking the tenor saxophone.

#### Structural Timeline

1. **`[0:00 - 0:25]` Intro:** Wind chimes, transparent piano chords, and light shakers establishing the seaside atmosphere.

2. **`[0:25 - 1:10]` Verse A:** Tenor saxophone introduces the main lyrical melody over gentle piano and conga accompaniment.

3. **`[1:10 - 1:55]` Chorus B:** Bright, uplifting modulation; tenor saxophone soars into its expressive upper register.

4. **`[1:55 - 2:35]` Bridge / Solo:** Call-and-response interplay between a sparkling piano solo and an emotional tenor saxophone solo.

5. **`[2:35 - 3:20]` Final Chorus & Outro:** Return of the main theme, fading out smoothly with piano and percussion resonance.

#### Lyria 4 Prompt Specification

```
1980s Japanese City Pop ballad instrumental, bright and uplifting summer ocean breeze atmosphere, 84 BPM. Expressive and warm tenor saxophone playing the main vocal-like melody with rich breathy tone and smooth vibrato, clearly separated in the center mix. Accompanied by sparkling acoustic and electric piano chords, light summer percussion including congas, shakers, and subtle wind chimes, supported by a warm soft bassline. No vocals, instrumental only. Clean audiophile studio recording, wide stereo imaging, nostalgic 80s Tokyo seaside resort vibe.

```

## 3. Future Engineering Roadmap

* **Audio Chain Upgrade:** Deploy a dedicated 5m High-Speed 4K HDMI cable directly from `PC-HM750PAW` to `SONY STR-DN2030` (`HDMI IN - for AUDIO`) to unlock full `24-bit / 192kHz` LPCM playback.

* **Automated Multi-Track Score Generation:** Explore fundamental frequency ($f_0$) tracking, onset/offset envelope quantization, and instrument-specific formant/range routing to output playable multi-track `SMF Format 1` scores directly from WAV masters.

### Audio Assets (English)
The audio files (`.mp3`) included in this repository were generated using Google's music generation AI (Lyria).

* **Terms of Use:** Released as royalty-free audio. You are free to download, play, and use these files in personal or commercial projects (attribution is optional).
* **AI Generation Notice:** These tracks are AI-generated, and the publisher claims no copyright over them. They may contain Google's SynthID audio watermark.
* **Disclaimer:** These audio files are provided "AS IS", without warranty of any kind. The publisher assumes no responsibility or liability for any accidental similarity to existing copyrighted works or any damages arising from the use of these files. Use at your own risk.

* [Seaside Breeze.mp3](https://github.com/YoshiakiKoizumija142397/spec-driven-ai-music/raw/main/Music/Seaside%20Breeze.mp3)
* [Shinjuku Twilight (Vocal Ver).mp3](https://github.com/YoshiakiKoizumija142397/spec-driven-ai-music/raw/main/Music/Shinjuku%20Twilight%20(Vocal%20Ver).mp3)
* [Shinjuku Twilight.mp3](https://github.com/YoshiakiKoizumija142397/spec-driven-ai-music/raw/main/Music/Shinjuku%20Twilight.mp3)