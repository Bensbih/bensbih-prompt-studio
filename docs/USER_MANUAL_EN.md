# BENSBIH PROMPT STUDIO - User Manual (en) - v1.5.9

## 1. What this app is

- BENSBIH PROMPT STUDIO is a workbench for building and organizing prompts. It works offline and needs no account.
- The design is light and airy: white header, mint background, rounded cards with icons, and clear green buttons.
- The logo: a mint tile with an emerald border carrying the letters BPS from the program name, with a lime spark. It appears in the header and as the app icon.
- All your data (prompts, roles, commands, tests) is stored locally in your browser only and never sent to any server. The only exception is optional: anonymous statistics and feedback that you choose to send, which never contain prompt text.
- The single html file carries everything inside it. Your data is tied to the file location and name: do not move or rename it after first use.
- Export a backup regularly from the Data screen. The backup is your only safety net.

## 2. The Studio

- Three modes: auto (the app writes everything from your description), assisted (it suggests, you edit), manual (you fill every field).
- Write what you want in "Describe what you want". Categories are detected automatically.
- Pick suggested roles and commands by tapping them, or enable "Show all tools" to browse everything.
- Command insertion: symbol as-is, symbol with explanation, or natural-language instruction. Your choice is saved.
- Supporting materials: paste text or attach a small text file (txt/md/json/csv up to 200 KB) to add it to the CONTEXT section. Non-text files are rejected.
- Press "Generate prompt", then "Copy all" or "Save" to the library. "Analyze" gives a quality score out of 100 with what is missing.
- The "Copy prompt and open platform" bar copies the prompt and opens the platform site so you paste it there yourself.

Examples:
- Example: type "Write a short video ad for a men's fragrance" in the description and press Generate. Expected: a ready 4-section prompt (ROLE/TASK/CONTEXT/OUTPUT).
- Example: set insertion to "natural-language instruction" with /CONCISE selected. Expected: the prompt shows "keep the answer short..." instead of the symbol.
- Variables example: "{{name}} is a marketing expert. Write a plan for {{product}}" with name=Khalid, product=honey. Expected: a filled copy.
- Scan example: paste "reach me at test@example.com or 0612345678". Expected: an email and a phone warning before sharing.
- Compare example: pick two versions of one prompt. Expected: a structural table then a line diff - deletions struck in red, additions in green.
- Test log example: platform=ChatGPT, rating=4, note="Arabic formatting good". Expected: the row appears in your log and feeds the Reports average.

## 3. Library and import

- All saved prompts: search, favorites (star), edit, tags, and use counts.
- Editing a prompt saves the old version under "Versions"; you can restore it or see the highlighted diff.
- Starter drafts (starter tag) are assistant-written starting points; edit them freely, your edits always win.
- Owner prompts (owner tag) are his original texts as sent, kept beside improved versions only where the improvement is real; originals are never touched. His sent command codes (owner tag on the Commands screen) were added as-is.
- Batch import: paste text from Word or a txt file into the import card, preview, then import the selection. Duplicates are flagged and nothing existing is touched.

Examples:
- Import example: paste "1. Write a marketing plan for a cafe
2. Summarize a study chapter in 5 points" and press Parse. Expected: "Found 2"; select and import them.
- Restore example: edit a prompt, open "Versions", press Restore. Expected: the old text returns and your edit is kept as a version.

## 4. Tools

- Variables: detects {{name}} variables and fills them with your values.
- Sensitivity scan: finds sensitive data (emails, phones, keys) before you share a prompt.
- Improve: conservative rule-based cleanup (no rewording) with a report of what changed and why.
- Merge: merges several prompts, flagging duplicates and conflicts; originals are never touched.
- Compare: two prompts give a structural table plus a highlighted line diff; three or more give the table only.
- Split and chain: splits a complex task into linked stages with validation criteria.
- Test log: record your own results on platforms (rating 0-5 and notes). The app does not test platforms itself.
- Explain: why the app suggested a role or command, at two levels (beginner/advanced).

Examples:
- Local text example: paste a long prompt into Scan and Compare with another version. Expected: instant structure and diff with no internet.
- External example: copy the "text reverse engineering" starter from the library into ChatGPT with an article. Expected (from the platform, not the app): a structure map and a reusable template.

## 5. Roles

- 43 built-in professional roles. Add, edit, copy, or disable your own.
- Role merge combines related roles into one, keeping the originals.

Examples:
- Example: add the role "Legal translator" tagged translation. Expected: it appears in suggestions when the description mentions legal translation.

## 6. Commands

- 76 suggested commands in 24 function types. All are "Not verified" until you try them on real platforms and confirm.
- Add, edit, categorize your own, and manage aliases.
- The import button accepts text formatted as: command — description (one per line).
- "Restore default commands" brings back the original set without deleting your additions.

Examples:
- Import example: paste "/BRIEF — keep answers to 3 lines" in command import. Expected: the command is added as "Not verified".
- Verify example: after the command works on a platform, set it to "Verified". Expected: the dashboard unverified counter drops.

## 7. Templates

- 9 ready templates (image, translation, code, and more). Pick one, fill its variables, use the result.
- You can save any library prompt as your own template.
- Framework editor: the four core sections (ROLE/TASK/CONTEXT/OUTPUT) are fixed; you can add and name more sections.

Examples:
- Example: pick the "Image generation" template and fill subject=classic car, style=cinematic. Expected: a complete image prompt ready to copy.

## 8. Collections

- Group related prompts into a collection (project, client, topic).
- Export a collection as a json file to share, and import collections the same way.

Examples:
- Example: create a "Restaurant project" collection, add 3 prompts, export. Expected: a json file your trainees can import the same way.

## 9. Platforms

- A directory of AI platform names and links. Prices and limits are marked "Not verified" because they change and were not confirmed.
- You can write and save your own notes per platform (for example: works well for images).

Examples:
- Example: on the ChatGPT platform save the note "good Arabic support, limited free tier". Expected: the note persists when you return.

## 10. AI via your own key (optional)

- Off by default. If you want, save your own API key: it is stored encrypted on your device only and never included in backups.
- Before anything is sent externally you see an explicit consent and a preview of exactly what will be sent.
- Without a key everything works locally; the key only adds optional cloud services.

Examples:
- Example: save an API key, then ask to improve a prompt. Expected: a consent screen plus a preview of the exact text before anything is sent; Cancel stops everything.

## 11. Data and backups

- Export full backup: one json file with all your data. Import merges and never overwrites (conflicts get renamed).
- On Chrome/Edge two optional buttons appear: save the backup straight into a file you choose, and open one back.
- Google Drive backup: built but inactive until you create your own Google client ID (steps in the Drive guide).
- The dashboard reminds you when a backup is overdue.

Examples:
- Example: press "Export full backup". Expected: a bps-backup-2026-12-02.json file with all your data.
- Merge example: import the same file again. Expected: a "0 added, all skipped" report and nothing changes.

## 12. Reports

- Statistics from your local data only: prompt, favorite and starter counts, language and tag distribution, most used, command verification status, test results, and your recent activity.

Examples:
- Example: after saving 45 prompts, 12 of them English, open Reports. Expected: the language card shows en - 12 with a clear bar.

## 13. Change log

- Every change to the app is recorded with an id, reason, status (done/deferred/waiting), test status, and version. This log is part of the agreed way of working.

Examples:
- Example: search the log for A-025. Expected: the "Command insertion modes + supporting materials" record with its reason, done/tested status, version 1.5.0-p3.6.

## 14. Dashboard

- The home page: chooser cards with icons that take you to every screen (Studio, Library, Tools...) with a short description and an "Open" link.
- Below them: quick numbers (prompts, roles, unverified commands), last backup, and recent prompts.

Examples:
- Example: when a backup is due, the dashboard shows "Reminder: back up now" with the days since the last backup.

## 15. Install and updates

- From the single file: works immediately with no install. To update, replace the file with the new version.
- This app is a single file: "Add to Home Screen" only creates a shortcut, not an installable app.

Examples:
- Example: you received BENSBIH_PROMPT_STUDIO.txt. Expected: rename it to .html and open it in Chrome - it works fully offline.

## 16. Activation and license

- Trial: the full program is free for 30 days from first use. After that the core tools (prompt builder and library) stay free and unlimited forever, and the advanced tools keep working with renewing limits: AI assistant 5/day, tools suite 10/day, reverse engineering 5/month, Drive backup 2/month, pack export 3/month.
- Activation: a code from the author lifts every limit. The code is bound to your device code: find it in About → Version and activation with a copy button, send it to him on WhatsApp, and he sends back your activation code.
- Every copy of the program accepts activation directly: the published link and the local HTML file both carry the verification key automatically since this version.
- Reinstalling, clearing browser data, or changing device changes your device code, so you need a new code from the seller; your data is never deleted in these cases.
- Clock protection: if the device clock goes back by more than a day, activation pauses with a clear message; correct the device date and time and full activation returns by itself, data kept.
- Honesty: limits are enforced inside the app on your device and are a light protection, not a technical wall; the written license (LICENSE file) is the reference.

Examples:
- Example: open About → Version and activation, copy your device code and send it to the seller on WhatsApp. Expected: he sends back a device-bound code; after entering it you see "Fully activated. Every tool is unlimited".

## 17. Languages

- The interface comes in 4 languages (Arabic, English, French, Spanish) plus a Darija draft that needs your review.
- Interface language and prompt language are separate: Arabic interface with English prompts is fine.

Examples:
- Example: Arabic interface + English prompt language. Expected: Arabic menus with an English generated prompt, no mixing.

## 18. Reverse engineering (new feature)

- Pick the material type from 7: image, audio, video, website/app, zip file (its file list only), text/code, written document.
- For each type the app builds a dedicated Arabic prompt from real analyst practice, editable before copying.
- Each type comes with tailored guidance: the fitting platform kinds (from your platform file), how to run the material there, and honest limits.
- Copy the prompt, then paste it into the platform with the material. Copy & open does both in one step; Send to studio opens it in the studio for editing and saving.
- Core honesty: the app never uploads or analyzes a file itself; analysis happens in the platform you choose.
- The direct in-app analysis route (with your own API key) is a later, designed-only route, off, and its formats were not tested with a real key.

Examples:
- Example: to extract a YouTube video prompt, open Reverse engineering, pick Video, read its guidance (auto captions, SRT/VTT files), edit the prompt, then copy it and paste it into the platform with the video link. Expected: the video-generation prompt (documented hypothesis) with a confidence score and evidence.

## 19. Connecting the app to the internet and AI platforms (detailed)

- The app never connects to the internet by itself: no accounts, no tracking, and no automatic sending except the optional anonymous statistics you accept once (off by default, one small ping a day, no prompt text). Connection happens 3 ways, all started by you.
- Way 1 (primary, works today): the "Copy prompt and open platform" bar in the Studio. It copies the prompt and opens the platform site in a new tab, and you paste it there with your own account. Fully tested and works from the local file.
- Way 2 (optional): AI via your own API key from the AI screen. The key is stored encrypted on your device and never enters backups. Before any request you see a consent and a preview of the exact text. Honest note: this path is MOCK-TESTED only and has never run against a real provider; treat your first real use with your own key as a first trial.
- Way 3 (optional): Google Drive backup. It needs two steps outside the app: host the app on an https link (the publishing guide covers free GitHub Pages), then create your own Google OAuth client ID and paste it on the Data screen. After pasting, tap "Connect Google account" once and approve in the popup; Backup and Restore buttons then appear, plus a "Disconnect" button that revokes access. Tapping Connect with no client ID opens the 5-step setup card instead of failing. Honest note: the code is built and MOCK-TESTED only and has never talked to real Google.
- Status summary: copy-and-open = actually tested. API key = mock-tested. Drive = mock-tested, waiting for your client ID.
- General rule: every feature that needs an API also has an interim no-key route, a dedicated ready prompt you copy and run on the platform yourself. The AI screen offers them for improve, generate, translate and analyze, and the Reverse engineering screen for the 7 material types.

Examples:
- Copy-and-open example (real, tested): generate a prompt, choose ChatGPT, press "Copy prompt and open platform". Expected: chatgpt.com opens in a new tab with the prompt in your clipboard; paste with Ctrl+V.
- API key example (mock only): paste your key on the AI screen and ask to improve a text. Expected: a consent screen showing the exact outgoing text, and Cancel sends nothing. Never tried on a real provider yet.
- Drive example (mock only): after publishing on GitHub Pages and pasting your client ID, press "Back up to Drive". Expected: a backup file in the app’s hidden Drive folder. Never tried with real Google yet.
- No-key example: on the AI screen, the No API key card: pick Translate a prompt, copy the ready prompt, and paste it into any platform with the prompt, the target language and the level. Expected from the platform: the translation, keeping variables, commands and numbers intact.

## 20. Honest limits and troubleshooting

- Tested on desktop Chrome and Firefox; real phones, Safari, and Edge are not tested yet.
- Blank page? Reopen the file in Chrome/Edge. Missing data? Make sure you open the same file in the same browser (data is tied to both).
- Restoring a backup only merges: it never deletes or replaces anything existing.
- The app does not see the internet, does not convert files, and does not read images; any claim otherwise is wrong.

Examples:
- Example: you opened the file in another browser and your data was gone. Fix: expected - the data lives in the first browser; import your backup there if you want to move.

