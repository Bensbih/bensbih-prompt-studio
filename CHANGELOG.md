# Changelog

BENSBIH PROMPT STUDIO (BPS). Public summary of notable changes. The full internal log (numbered A-xxx records) is kept by the author.

## 1.5.11 (2026-12-10)
- Library references now come in the language of the prompt. With "Blend library references" on (the default), an Arabic prompt no longer carries an English sentence from a library prompt, and an English prompt no longer carries an Arabic one. The reference is built from the part of the library prompt that is written in the prompt language; if there is not enough of it, the reference is left out.
- References are chosen by category and tags instead of shared words. A request that has no clearly related library prompt now gets no reference at all, instead of a wrong one (a PDF-to-digital prompt or a CV prompt for a parent reminder email, for example).
- The commands screen button says what it does: "Mark as unverified" / "تعليم كغير متحقق" (also French and Spanish) instead of repeating the badge word next to it.
- The "Constraints" and "Target platform" lines inside a generated prompt follow the prompt language too.
- No layout, colours, logo or organisation were changed, and the 1.5.9 and 1.5.10 files are untouched. This release replaces `index.html` only (plus this change log).

## 1.5.9 (2026-12-08)
- Activation: every copy of the program (the published link and the local HTML file) accepts device-bound activation codes directly. The copy carries only a public verification key; nothing secret is inside.
- License: BPS Trial License (English and Arabic texts, draft pending lawyer review). Full 30-day trial, then core tools stay free and advanced tools keep working with renewing limits.
- Clock protection: if the device clock is moved back by more than a day while a time-limited code is active, activation pauses with a clear message and returns when the date is corrected. Data is kept.
- Public library: the owner prompts inside the public copy are scrubbed of personal data (generic fill-in templates).
- About page: the phone note now says plainly that the single-file app is not an installable app; "Add to Home Screen" creates a shortcut only. User manuals and help text corrected to match.
- Manuals: new section on activation and license in all four languages.
- Package: English README, NOTICE, screenshots, and font license texts (SIL OFL 1.1) added.

## 1.5.8 (2026-12-07)
- Internet pill in the top bar showing the real connection state; tapping it switches the app's own internet use off and on (statistics ping, feedback form, site-opening buttons, optional AI send, Google Drive backup).
- Optional anonymous usage statistics, asked once at first run, off unless you accept. No prompt text is ever sent.
- In-app feedback card and prompt suggestions.

## 1.5.7 (2026-12-07)
- Studio: the copy-and-open platform row now sits above the result box and is visible without scrolling on a 1366x768 screen.

## 1.5.0 and earlier (2026-12-02 to 2026-12-07)
- First complete build: prompt studio (auto, assisted, manual), 43 roles, 76 suggested commands in 24 function types, library with versions, tools (variables, sensitivity scan, improver, merge, compare, split and chain, test log, explain), templates, collections, reverse-engineering guided mode, reports, backup export and merge-import.
- Languages: Arabic, French, English, Spanish (plus a Darija draft). Embedded fonts, works offline.
- Optional AI screen using your own API key (off by default, encrypted key, consent and preview before anything is sent) and optional Google Drive backup. Both were tested only against local mock servers, not real providers.
