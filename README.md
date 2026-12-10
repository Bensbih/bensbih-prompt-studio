# BENSBIH PROMPT STUDIO: offline prompt workbench for AI

Version 1.5.11 - edition of 10 December 2026 - by Formateur Bensbih Mohamed (الأستاذ محمد بنصبيح), Benyaze.Matique Training Center, Tétouan, Morocco (computer training since 2003)

Build, score, save and reuse the prompts you give to ChatGPT, Claude, Gemini, Canva and other AI tools. It runs in the browser as **one HTML file**, with no account and no server. Your data stays in your browser. Interface in **Arabic, French, English and Spanish** (a Moroccan Darija draft is included).

> **Trial license.** Free 30-day full trial, then the core tools stay free and the advanced tools keep working with renewing limits. An activation code from the author lifts the limits. See "License and activation" below. The license text is a draft that a lawyer has not reviewed yet.

## Screenshots

| | |
|---|---|
| ![Dashboard](screenshots/01_dashboard_en_v1.5.9.png) | ![Prompt Studio, describe what you want](screenshots/02_studio_form_en_v1.5.9.png) |
| Dashboard | Studio: describe what you want |
| ![Generated structured prompt with score](screenshots/03_studio_result_en_v1.5.9.png) | ![Templates](screenshots/04_templates_en_v1.5.9.png) |
| Generated prompt (role, task, context, output) with a score | Ready templates and the 4-part prompt structure |
| ![Roles](screenshots/05_roles_en_v1.5.9.png) | ![Tools, variables](screenshots/06_tools_variables_en_v1.5.9.png) |
| Roles manager (43 default roles) | Tools: variables found in a text |
| ![AI optional, off by default](screenshots/07_ai_optional_off_en_v1.5.9.png) | ![Data and backup](screenshots/08_data_backup_en_v1.5.9.png) |
| Optional AI screen (off by default) | Backup, restore and optional Drive backup |
| ![Version and activation](screenshots/09_license_activation_en_v1.5.9_r2.png) | ![Mobile Studio](screenshots/10_mobile_studio_en_v1.5.9.png) |
| Version and activation card | Mobile layout |

## What it does

- **Prompt Studio:** describe what you want, the program builds a structured prompt (role, task, context, output) with local rules, scores it, and suggests roles and commands. Three modes: automatic, assisted, full manual. No AI is built in; generation and scoring are local rules.
- **Library:** save prompts with tags, favorites and versions; search; batch import from text. Backup export and merge-import that never overwrites.
- **Tools (local rules, no AI):** variables, sensitivity scan (finds personal data), improve, merge, compare, split and chain, test log, explain.
- **Roles, commands, templates, collections:** a roles manager (43 default roles), a commands manager, ready templates with an editable prompt structure, and collections with export and import.
- **Reverse engineering:** guided prompts to describe an image, audio, video, web page, project or document in order to recreate it on a platform. The app never analyses the item itself.
- **Platforms:** official links to AI platforms. No prices are shown, and a note field lets you keep your own verification date.
- **Reports and change log:** your library in numbers, and a numbered change log inside the app.
- **Help:** a full manual in 4 languages inside the app (also in `docs/`).
- **Optional AI (off by default):** with your own API key, explicit consent, an encrypted key and a preview before anything is sent. Without a key, every task is a ready prompt that you copy to the AI site of your choice.
- **Internet switch:** a pill in the top bar shows the real connection state. Tapping it stops all internet use by the app (statistics, feedback form, site-opening buttons, optional AI, Drive backup) until you tap it again.
- **Data:** stays in your browser. JSON backup and restore, optional manual Google Drive backup (needs your own Google client ID, `drive.appdata` scope only).
- **Digits:** Western digits 0-9 in every language.

## Run it

**Option 1: single file, no install.** Download `index.html`, double-click it, use Chrome or Edge. No internet, no server. Fonts are embedded. Your data is tied to the file name and location: do not move or rename the file after first use, and export backups.

**Option 2: hosted page.** Host this repository with GitHub Pages (Settings > Pages > Deploy from a branch > main > / (root)) and open the https link. The page needs the internet to load; the data stays in your browser. Note: this package is a single file. It does not include the extra files needed to install it as an app, so "Add to Home Screen" only creates a shortcut.

Data lives per address: the file on your computer and the hosted page are different places. To move, use Data > Export full backup, then Import.

## License and activation

- **License:** BPS Trial License (see `LICENSE`, Arabic version in `LICENSE_AR.txt`). It is **source-available, not open source**.
- **Free trial:** the full program for 30 days from first use.
- **After the trial:** the core tools (prompt builder and library) stay free and unlimited. The advanced tools keep working with renewing limits: AI assistant 5 uses per day, tools suite 10 per day, reverse engineering 5 per month, Drive backup 2 per month, pack export 3 per month.
- **Activation code:** an activation code from the author lifts every limit. The code is personal, not transferable, and tied to one **device code** (HD-...) shown in About > Version and activation. After a reinstall, a data wipe or a device change you need a new code. Your data is never deleted when a code expires or the device changes.
- **How to activate:** open About, copy the device code, send it to the author on WhatsApp **+212659517420**. You receive an activation code to paste in the same card. The published page and the downloaded `index.html` both accept the code; no separate file is needed. No online payment and no account. No price is published here (GitHub Pages bars commercial transactions); price and terms are agreed directly with the author.
- **Your outputs are yours:** prompts, texts and documents you create with the program may be used freely, including commercially.
- **Not allowed without the author's written permission:** selling, renting or redistributing the program, its library or its codes, and removing the license or author notices.
- **Clock integrity:** the program records the date of each use. If the device clock goes back by more than one day, activation pauses with a clear message and returns by itself when the date is corrected. Data is never deleted. Honest limit: the limits are enforced inside the app on your device and are a light protection, not a technical wall. The written license is the reference.
- **Licensor:** Bensbih Mohamed (محمد بنصبيح), Formateur, Benyaze.Matique Training Center, Tétouan, Morocco.
- **Draft notice:** the license text is a draft to be reviewed by a lawyer or official advisor before any sale. This is not legal advice.
- The program **name and logo are not licensed** for reuse (see `NOTICE`). Fonts (Cairo, Tajawal, Inter) are under the SIL Open Font License 1.1; their license files are in `licenses/fonts/`.

![Version and activation](screenshots/09_license_activation_en_v1.5.9_r2.png)

## Privacy: anonymous usage statistics (opt-in)

Off by default. The app asks once, at first run, with one sentence, and you can change the choice any time in About. With your consent, at most one anonymous ping per day goes to the author's own Google Form, only when online: a random anonymous install id, the app version, the language, this month's use count, and whether the copy is activated, nothing else. No IP address is stored or processed by the author. The Feedback card sends your rating and notes only when you press its button yourself. Never sent: prompt texts, names, contacts, license codes, customer data or files.

## Tests and what was not verified

Before release the program is tested in headless Chrome and Firefox ESR: generation and scoring, library and versions, tools, roles, commands, collections, backup and merge-import, 4 languages and RTL, mobile layouts, license trial limits and activation, clock rollback, and the optional AI and Drive screens against local mock servers.

**Not verified:** real calls to AI providers (direct API mode was tested only against a local mock server), real Google sign-in and Drive upload, installation on real phones, the Moroccan Darija wording (draft, awaiting review by the author), the 76 suggested command starters (marked unverified until reviewed). Platform prices and limits are deliberately not included because they change.

## Repository contents

- `index.html`: the program (single file).
- `docs/USER_MANUAL_EN.md`, `_FR.md`, `_ES.md`, `_AR.md`: user manual.
- `extras/`: prompt and command libraries as text files (public set).
- `LICENSE`, `LICENSE_AR.txt`, `NOTICE`, `licenses/fonts/`: licenses and notices.
- `CHANGELOG.md`: public summary of changes.
- `README_AR.md`: Arabic summary.
- `screenshots/`: images used in this page.

## Credits

Created, designed and developed by Formateur Bensbih Mohamed (الأستاذ محمد بنصبيح), Benyaze.Matique Training Center (Centre de Formation Benyaze.Matique), Tétouan, Morocco, since 2003.
