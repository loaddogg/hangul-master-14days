# Read Hangul in 14 Days · Official Free Audio & Flashcards

Free companion hub for **Read Hangul in 14 Days: The Real-Sound Korean Master Workbook** — written by a Native Korean Author (Sungchul Shin).

**Live site:** https://loaddogg.github.io/hangul-master-14days/

## What is here

| Section | QR link | Contents |
|---|---|---|
| Audio player | `/` (main hub) | 120 Korean audio tracks — 40 jamo letters, 60 core words, 20 real-world phrases |
| Hangul letters | `#jamo` | 40 jamo tracks (14 basic consonants, 5 double consonants, 10 basic vowels, 11 compound vowels) |
| Core words | `#words` | 60 words: batchim 7 sounds, final-letter spotlight, liaison, nasalization, liquidization, tensification, cafe menu, subway & signs, K-culture essentials |
| Phrases | `#phrases` | 20 phrases: greetings, ordering, directions, shopping, feelings |
| Flashcards | `#flashcards` | Digital flashcards with tap-to-flip, romanization ON/OFF, shuffle and audio |

## Downloads

- `downloads/flashcards_anki_quizlet.csv` — 120 cards (Anki / Quizlet ready, UTF-8)
- `downloads/audio_120_tracks.zip` — all 120 MP3 tracks
- `downloads/flashcards_paper_96.json` — 96-card cut-out paper flashcard data (16 pages × 6)
- `curriculum_audio.json` — master curriculum & audio manifest
- `qr/` — print-ready QR codes (1215 × 1215 px)

## How it is made

- **Pronunciation & romanization:** `hangul_pron.py` standard-pronunciation engine (표준 발음법 + Revised Romanization, NIKL 2000). Every track is generated and re-checked field by field — 640 checks, 0 mismatches.
- **Audio:** Microsoft Edge neural TTS via `edge-tts` (voice `ko-KR-SunHiNeural`, rate −10%).
- No real brand, trademark or chain-store name is used anywhere.

© 2026 Sungchul Shin. Free to use alongside the workbook.
