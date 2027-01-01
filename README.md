# YapCam Teleprompter

Write your video script in Obsidian and read it to the camera from there. The plugin turns the note you are in into a teleprompter, tells you how long it takes out loud, and gives you 11 ready-made video scripts in English, Spanish, German, French, Portuguese and Japanese.

![A note being read in the teleprompter](./preview.png)

## What it does

- **Reads your note.** The text scrolls at the speed you speak, set in words a minute. Properties, comments, code and images are left out. Headings show where you are and are not counted.
- **Stays in step.** Edit the note while the teleprompter is open and the text follows. Click or press Space to pause, scroll to where you want to go on.
- **Sits under your camera.** On a computer it can open in its own window. Text size, column width and mirrored text for a glass teleprompter are one click away.
- **Times the script.** The status bar shows how long the note takes to say.
- **Starts you off.** "Insert a ready-made video script" adds a script to the note: a YouTube video, a channel trailer, a Reel or Short, a LinkedIn video, a course lesson, a course promo, a property tour, a real estate agent's introduction, a sales video, a follow-up after a call, an introduction of yourself. Replace the words in brackets.

It works on computers, phones and tablets, and speaks the language Obsidian is set to when that is one of the six.

## Installation

### From Obsidian Community Plugins

1. Open **Settings** > **Community plugins** in Obsidian.
2. Turn off **Restricted mode** if it is enabled.
3. Click **Browse** and search for **YapCam Teleprompter**.
4. Click **Install**, then **Enable**.

### Manual installation

1. Download `main.js`, `manifest.json`, and `styles.css` from the [latest GitHub release](https://github.com/founden-bot/yapcam-obsidian/releases/latest).
2. Create the folder `<your-vault>/.obsidian/plugins/yapcam-teleprompter/` and copy those three files into it.
3. Reload Obsidian, then enable **YapCam Teleprompter** under **Settings** > **Community plugins**.

## Usage

1. Open any Markdown note containing your video script.
2. Open the Command Palette (`Cmd/Ctrl + P`) and run **YapCam Teleprompter: Read this note in the teleprompter** (or select part of a note and run **Read in the teleprompter** from the editor menu).
3. Position the teleprompter pane or pop-out window near your camera, adjust speed (words per minute), text size, column width, or mirror mode for a glass teleprompter, and press **Space** (or click) to start and pause scrolling.
4. To start from a template, run **Insert a ready-made video script** and pick one of the 11 scripts in your language.
5. For voice-following scroll in a browser or filming on a phone, run **Follow my voice (opens the browser teleprompter)** or **Film with this script on a phone**.

Configure default reading speed (WPM), text size, and layout options under **Settings** > **YapCam Teleprompter**.

### Commands

| Command | What happens |
| --- | --- |
| Read this note in the teleprompter | Opens the note in the teleprompter |
| Read in the teleprompter | The same for the text you selected (also in the editor's menu) |
| Insert a ready-made video script | Pick one of 11 scripts in your language |
| Follow my voice (opens the browser teleprompter) | Opens the script on yapcam.cc, where the text follows your voice and you can film with your webcam |
| Film with this script on a phone | Makes a link and a QR code to open the script on your phone |

In the teleprompter: Space starts and pauses, the up and down arrows change the speed, plus and minus change the text size, Home goes back to the top.

## What leaves your vault

Nothing, unless you use one of these two commands:

- **Follow my voice** opens `yapcam.cc/teleprompter` in your browser with the script after the `#` of the address. A browser does not send that part to a server, so the text stays on your computer. A script too long for an address is copied to your clipboard for you to paste.
- **Film with this script on a phone** sends the script and the note's name to `yapcam.cc` after you press the button in its dialog. They are kept there for 30 days behind a private link and then deleted.

The plugin has no telemetry and needs no account. [Privacy policy](https://yapcam.cc/legal/privacy).

## What it costs

The plugin is free. So is reading in the browser teleprompter. YapCam, the company that makes this plugin, sells optional paid plans for its [iPhone app](https://yapcam.cc) and for unlimited webcam recording in the browser. The plugin never asks you to buy them.

## Scripts and guides

The scripts are free to use, change and publish. Each has a page that explains its parts and shows it filled in: [English](https://yapcam.cc/script-templates), [Español](https://yapcam.cc/teleprompter/es/guiones), [Deutsch](https://yapcam.cc/teleprompter/de/skripte), [Français](https://yapcam.cc/teleprompter/fr/scripts-video), [Português](https://yapcam.cc/teleprompter/pt/roteiros), [日本語](https://yapcam.cc/teleprompter/ja/daihon).

## Build it yourself

```sh
npm ci
npm run build
npm test
```

`test/app.mjs` runs the plugin in the real Obsidian app; the workflow in `.github/workflows` shows how. Every release is built there and carries a [build attestation](https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations).

Found a problem? [Open an issue](https://github.com/founden-bot/yapcam-obsidian/issues).

## License

[MIT](LICENSE)

## Companion Creator Workflows (2027)

- **Apple Shortcuts Pack (iPhone, iPad & Mac):** [yapcam.cc/shortcuts](https://yapcam.cc/shortcuts) (1-tap Share Sheet from Apple Notes, ChatGPT, Notion, and Safari straight to iPhone 4K camera)
- **Alfred Workflow for macOS:** [yapcam.cc/alfred](https://yapcam.cc/alfred) (type `yc` for live 157 WPM timing and instant handoff)
- **VS Code, Cursor & Windsurf Extension (`.vsix`):** [yapcam.cc/vscode](https://yapcam.cc/vscode) (live status-bar WPM skipping frontmatter and code blocks)
- **Obsidian & Logseq Plugins (MIT):** [yapcam.cc/obsidian](https://yapcam.cc/obsidian) | [yapcam.cc/logseq](https://yapcam.cc/logseq)
- **YapCam for iPhone, iPad & Apple Silicon Mac:** [App Store](https://apps.apple.com/app/id6809358324) (codes `START2027` for 1 month free Yearly or `JAN2027` for 2 weeks free Monthly through Jan 31, 2027)

---

<!-- jan2027-switcher-matrix -->
## Switching From BIGVU, PromptSmart, CapCut, or Fixed-Speed Teleprompters (January 2027)

- **Side-by-side switcher guides:** [YapCam vs BIGVU ($24.99/mo)](https://yapcam.cc/vs/bigvu?utm_source=github&utm_medium=community&utm_campaign=jan2027_switcher&utm_content=yapcam-obsidian) · [vs PromptSmart Pro](https://yapcam.cc/vs/promptsmart-pro?utm_source=github&utm_medium=community&utm_campaign=jan2027_switcher&utm_content=yapcam-obsidian) · [vs CapCut 5,000-char limit](https://yapcam.cc/vs/capcut-teleprompter?utm_source=github&utm_medium=community&utm_campaign=jan2027_switcher&utm_content=yapcam-obsidian) · [OBS Studio Teleprompter](https://yapcam.cc/vs/obs-browser-teleprompter?utm_source=github&utm_medium=community&utm_campaign=jan2027_switcher&utm_content=yapcam-obsidian) · [YouTube & Online Courses](https://yapcam.cc/vs/best-teleprompter-for-youtube-and-courses-2027?utm_source=github&utm_medium=community&utm_campaign=jan2027_switcher&utm_content=yapcam-obsidian)
- **Try live with zero signup:** [Free voice-following browser teleprompter](https://yapcam.cc/teleprompter?utm_source=github&utm_medium=community&utm_campaign=jan2027_switcher&utm_content=yapcam-obsidian)
- **App Store Pro (iPhone, iPad, Apple Silicon Mac, separate purchase):** Redeem **`START2027`** for [1 full month free on Yearly](https://apps.apple.com/redeem?ctx=offercodes&id=6809358324&code=START2027) or **`JAN2027`** for [2 weeks free on Monthly](https://apps.apple.com/redeem?ctx=offercodes&id=6809358324&code=JAN2027) (through Feb 28, 2027).
- **Web Pro & OBS/Windows Voice (Stripe Checkout, separate purchase):** [7-day $0-today trial + 25% off with `START2027`](https://yapcam.cc/pricing?utm_source=github&utm_medium=community&utm_campaign=jan2027_switcher&utm_content=yapcam-obsidian) ($5.99/mo, $19/yr, $49 -> $36.75 once; OBS/Windows Web Pro Voice $9.99 -> $7.49 once, through Jan 31, 2027).

## Teams, Online Courses & Multilingual Playbooks (EN / DE / JA / ES)

- **B2B Sales, Agencies & Executive Teams (5 or 15 seats, 7-day trial):** [yapcam.cc/teams](https://yapcam.cc/teams?utm_source=github&utm_medium=readme&utm_campaign=course_sales_multilingual_2027) and [Send-a-Script](https://yapcam.cc/send-script?utm_source=github&utm_medium=readme&utm_campaign=course_sales_multilingual_2027)
- **Online Course Instructors & University Faculty:** [yapcam.cc/education](https://yapcam.cc/education?utm_source=github&utm_medium=readme&utm_campaign=course_sales_multilingual_2027) and [Slide Notes to Teleprompter](https://yapcam.cc/slide-notes-teleprompter?utm_source=github&utm_medium=readme&utm_campaign=course_sales_multilingual_2027)
- **Localized Hubs & 2027 PDF Playbooks:** [Deutsch (yapcam.cc/de)](https://yapcam.cc/de?utm_source=github&utm_medium=readme&utm_campaign=course_sales_multilingual_2027) | [日本語 (yapcam.cc/ja)](https://yapcam.cc/ja?utm_source=github&utm_medium=readme&utm_campaign=course_sales_multilingual_2027) | [Español (yapcam.cc/es)](https://yapcam.cc/es?utm_source=github&utm_medium=readme&utm_campaign=course_sales_multilingual_2027) | [Download v2027.8 Playbooks](https://github.com/founden-bot/video-script-templates/releases/tag/v2027.8)
## January 2027 Browser Teleprompter & Web Pro (Zero App Store Install)

Record straight in Chrome, Edge, Firefox, or Safari on Windows, Mac, Chromebook, or Linux with zero upload:

- **YouTubers & weekly creators:** [Weekly Talking-Head Batch Studio](https://yapcam.cc/weekly-video?utm_source=github&utm_medium=readme&utm_campaign=jan2027_web_pro) (film 4 videos in one sitting with mid-take **Say again** mistake auto-cut and script-matched `.SRT`/`.VTT` captions).
- **Founders, consultants & executive presenters:** [Client Update & Async Intro Studio](https://yapcam.cc/client-video?utm_source=github&utm_medium=readme&utm_campaign=jan2027_web_pro) (turn 3 to 5 bullets into eye-line cues with local lower-third name/role video branding).
- **Educators & course teams:** [University & Course Teleprompter](https://yapcam.cc/education?utm_source=github&utm_medium=readme&utm_campaign=jan2027_web_pro) (PowerPoint speaker-notes import, floating window over Canvas/Panopto/Zoom, and self-serve 5-seat `$69/yr` or 15-seat `$149/yr` passes).
- **Webinar hosts & sales teams:** [Floating Teleprompter over Zoom/Meet/Teams/Loom](https://yapcam.cc/floating-teleprompter?utm_source=github&utm_medium=readme&utm_campaign=jan2027_web_pro) and [Team Passes](https://yapcam.cc/teams?utm_source=github&utm_medium=readme&utm_campaign=jan2027_web_pro).
- **Direct Stripe Web Pro:** Free to start (`15 min/week` Follow voice, `3` recordings/floating windows per week). Unlimited Web Pro starts with a **7-day free trial with no credit card required ($0 today)**, plus **25% off** your first payment through Jan 31, 2027 with `START2027` (`$4.49` first month, `$14.25` first year, `$36.75` lifetime, or `$7.49` once for Web Pro Voice) at [yapcam.cc/pricing#web-pro](https://yapcam.cc/pricing?utm_source=github&utm_medium=readme&utm_campaign=jan2027_web_pro#web-pro).
