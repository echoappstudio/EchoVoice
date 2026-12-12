# Decisions

## Native and local

- A native SwiftUI app for macOS 26 on Apple Silicon. No Terminal, no local web server, no Python.
- Speech is made by Breeze TTS 2 (8-bit, `mlx-community/Breeze-TTS-2-mlx-8bit`) through mlx-audio-swift on MLX. It is the only engine: Qwen3-TTS (0.4.0–0.6.1) and Chatterbox Turbo (0.5.0–0.6.1) were retired in 0.7.0, and their identifiers remain only so older libraries still load. The model downloads once from Hugging Face into `~/Library/Application Support/EchoVoice/Models`, without a second copy in a shared cache; after that EchoVoice works offline.
- Voices, scripts, the Recordings list and audio files never leave the Mac. No accounts, analytics or uploads. The only other network use is the update check with GitHub.
- The model is loaded on demand and released after a configurable idle time, so it doesn't hold memory between uses.
- Breeze's weights have their own non-commercial license. EchoVoice is never sold.

## Voices

- A voice is one clip plus its exact transcript, which Breeze needs for cloning. Clips are converted to mono 24 kHz, silence is trimmed, quiet clips are raised, and clips must be 3 to 60 seconds of speech (8 to 25 recommended). Silent clips are refused; distorted or long clips get a note. A voice saved for Chatterbox without a transcript needs its words added before it can be used.
- Transcripts are written by Apple's on-device speech recognition (SpeechTranscriber) and always shown for checking before saving.
- Deleting a voice moves its clip to the Trash. Recordings made with it are kept.

## Generating audio

- Scripts of any length (up to 50,000 characters) are split at sentence boundaries into parts of about 25 seconds of speech. Long sentences break at commas, then spaces. A part that reaches the model's length limit is reported as possibly cut off.
- An optional delivery style (happy, calm, upbeat…) is passed to Breeze with the reference voice; styled generation takes about twice as long. Recordings remember their style and model.
- Each part's seed is derived from the recording's seed, so Same Take repeats a recording and New Take varies it. Regenerating a Qwen or Chatterbox recording uses Breeze and sounds different.
- The script stays in place after generating, so it can be tweaked and generated again. **New Script** clears the script and delivery style (keeping the voice, the last audio and the Recordings list) and offers Undo, which restores both.
- Parts are joined with short pauses between sentences and longer ones between paragraphs, and saved as 16-bit WAV through a temporary file, so a half-written file is never left behind.

## Wording

- The pages are Generate, Voices, Recordings and Settings. Buttons say exactly what they do: Generate Audio, New Script, Use voice.
- Privacy is stated once in full in Settings; other pages show a short “Processed on your Mac” note.
- Retired model downloads are never deleted automatically; the README says how to remove them by hand.

## Pearl Editorial design

- A deliberate light palette of warm ivory, deep teal, and ink, with Baskerville for headings and scripts and system text for controls.
- Top navigation keeps the original four destinations and keyboard shortcuts. The content column follows the window width up to a reading limit of 1680 points, and the Generate page grows to the height of the window: the script editor takes the spare room, and the voice column widens a little. At the standard window size nothing changes; below the minimum height the page scrolls. The pure sizing rules live in `PageLayout` and are unit-tested.
- The voice picker sits beside the script. Playback, regeneration, drag-out, deletion, and New Script with Undo keep their original behavior.
- CI captures the actual packaged SwiftUI screens at 1180×840, 900×620 and 2560×1440 (a full-screen stand-in) with temporary fictional fixtures, and fails if the script editor does not grow at the large size. Its capture entry point requires GitHub Actions; it does not access the normal library or download the voice model.

## App icon

- The icon is an Icon Composer file (`Resources/AppIcon.icon`: an ivory gradient background and a teal E monogram layer). The packaging script compiles it with `actool` into `Assets.car` and sets `CFBundleIconName`. On newer macOS versions an app with only a classic `.icns` can be shown shrunk onto a grey plate in the Dock.
- The classic `AppIcon.icns`, made from `Resources/AppIcon-1024.png`, is still bundled with `CFBundleIconFile` as a fallback.
- `actool` can exit successfully without compiling the icon, so the script checks that `Assets.car` exists and names `AppIcon`, in the app and in the ZIP.

Artwork can be regenerated with `swift Scripts/DrawPearlIcon.swift .`; it uses the macOS Baskerville glyph outline and writes the modern foreground, classic fallback, and README image.

## Build and distribution

- MLX's Metal code compiles only in Xcode, so CI builds with `xcodebuild` (with the Metal toolchain) instead of `swift build`, and the packaging script verifies that MLX's `default.metallib` is inside the app.
- Dependencies are pinned: mlx-audio-swift to a tested commit, and MLX, Hugging Face and transformers packages to exact versions.
- CI tests, packages and smoke-launches the app. Releases attach the tested ZIP and its checksum from the main-branch CI build.
- `Scripts/prepare-models.sh` resolves the exact pinned MLX dependency and applies hash-checked, idempotent source fixes before tests and packaging. The Qwen speaker-frontend fix and its CPU regression tests are kept as dependency tests, although Qwen is no longer an engine.
- Libraries from before model selection load with an absent model field; existing audio stays playable.
