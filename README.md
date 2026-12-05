<p align="center">
  <a href="https://1videotool.com"><img src="images/banner.png" alt="1VideoTool: Take a script to shots to a finished cut." width="100%"></a>
</p>

<h1 align="center">1VideoTool</h1>

<p align="center"><strong>Describe a video, draft it free, and render a finished MP4 on your own machine.</strong></p>

<p align="center">
  <a href="https://github.com/stoicsoft/1VideoTool-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/stoicsoft/1VideoTool-releases?label=latest&color=8A5A2B"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-8A5A2B">
</p>

<p align="center">
  <a href="https://github.com/stoicsoft/1VideoTool-releases/releases/latest"><strong>Download</strong></a>
  &nbsp;·&nbsp;
  <a href="https://1videotool.com">Website</a>
  &nbsp;·&nbsp;
  <a href="https://1videotool.com/changelog">Changelog</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/stoicsoft/1VideoTool-releases/issues">Report an issue</a>
</p>

---

1VideoTool is a local video studio for macOS, Windows and Linux. Describe a video in a sentence, or paste a
script, and it writes, designs, voices, scores, masters and checks a finished MP4 on your computer. It is
for people who need a real video without a long editing session, and for developers who want their coding
agent to make one. The director is the coding CLI you already use, and every production is a folder of
files you own.

- **Your coding agent is the director.** The CLI you already use writes the script and designs every scene, or any MCP client can ask for a video from chat.
- **Draft free, render locally.** A preview draft costs nothing, and voice, scenes, sound and mastering run on your machine. Cloud providers are optional, on your own keys.
- **A folder you own, no account.** A production is versioned JSON, media and ledgers on your disk. There is nothing to sign up for.

## Download

<!-- release:download -->
**Latest: [v0.21.0](https://github.com/stoicsoft/1VideoTool-releases/releases/tag/v0.21.0)**, released December 5, 2026.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon | [`1VideoTool_0.21.0_aarch64.dmg`](https://github.com/stoicsoft/1VideoTool-releases/releases/download/v0.21.0/1VideoTool_0.21.0_aarch64.dmg) | 106 MB |
| macOS, Intel | [`1VideoTool_0.21.0_x64.dmg`](https://github.com/stoicsoft/1VideoTool-releases/releases/download/v0.21.0/1VideoTool_0.21.0_x64.dmg) | 112 MB |
| Windows installer | [`1VideoTool_0.21.0_x64-setup.exe`](https://github.com/stoicsoft/1VideoTool-releases/releases/download/v0.21.0/1VideoTool_0.21.0_x64-setup.exe) | 83 MB |
| Linux, AppImage | [`1VideoTool_0.21.0_amd64.AppImage`](https://github.com/stoicsoft/1VideoTool-releases/releases/download/v0.21.0/1VideoTool_0.21.0_amd64.AppImage) | 252 MB |
| Linux, Debian and Ubuntu (.deb) | [`1VideoTool_0.21.0_amd64.deb`](https://github.com/stoicsoft/1VideoTool-releases/releases/download/v0.21.0/1VideoTool_0.21.0_amd64.deb) | 116 MB |
<!-- /release:download -->

- **macOS:** open the DMG and drag 1VideoTool into Applications. The app is signed with an Apple Developer ID and notarized, so it opens without a Gatekeeper warning. Pick `aarch64` for an M1 or later chip and `x64` for an Intel Mac.
- **Windows:** run the installer. It installs for the current user, with no admin rights needed. The installer is not signed with an Authenticode certificate yet, so SmartScreen warns on first run: choose **More info**, then **Run anyway**.
- **Linux:** both builds are for 64-bit Intel and AMD PCs. On Ubuntu and Debian, install the .deb with `sudo apt install ./1VideoTool_*_amd64.deb`. The AppImage runs on Ubuntu 22.04 or a distribution as new: make it executable with `chmod +x`, then run it.
- The `.app.tar.gz` files are what the in-app updater downloads. Use the DMG to install by hand.

Older versions are on the [Releases](https://github.com/stoicsoft/1VideoTool-releases/releases) page.

<!-- release:notes -->
## What's new in 0.21.0

- **Background updates.** A new version downloads while you work and installs when you quit. **Restart to update** installs it at once, and the app now checks every 6 hours while it runs.
- **Clone a finished video into variants.** Change the hook line, a host's voice or picture, the product image, the language or the aspect ratio. Each variant is its own production, only what changed is made again, and a batch holds up to 100.
- **Remake a video you like, as your own.** Add a local video as a **Reference**. 1VideoTool studies it on your computer into an editable shot sheet, then the director rebuilds every shot with your brand, words and cast. **A/B** plays the reference next to your remake.
- **Captions that know who's talking, and edits pinned to words.** Imported conversations find who speaks when, on your computer, and captions take each speaker's colour and name. The Editor's new **Words** view pins titles, sounds and trims to words in the narration.
- **Export a scene on its own, and 8-bit pixel explainers.** Save any page scene as a transparent WebM, a ProRes 4444 MOV, an MP4 or an offline web page. Ask for an 8-bit explainer and you get pixel art, pixel-font labels and a chiptune bed.
- **More agents, one MCP name.** Mistral Vibe and DeepSeek Harness can direct productions. AI agents now reach the app as `stoicsoft_1videotool`, and existing entries move on their own. Also fixed: a render that could hang with FFmpeg 9.1, and a timeout that could close other programs on Linux.

[Full release notes](https://github.com/stoicsoft/1VideoTool-releases/releases/tag/v0.21.0)
<!-- /release:notes -->

## Features

### Make a video

- **Prompt, draft, render.** Describe the video and Auto picks the kind, the frame and the length. **Preview first** drafts it with text cards and a scratch voice at no render cost, and **Render full video** shows the time, the scenes and the cost before anything spends.
- **Ten kinds of video.** Product demo, explainer, tutorial, social clip, story, blank, from a script (Fountain screenplays), trailer, brand film and music video. Each sets the length, the frame, the beats, the music bed and the loudness.
- **Directed by your coding CLI.** Claude Code, Codex, Cursor Agent, OpenCode, Kimi Code, Antigravity, Hermes Agent, Mistral Vibe or DeepSeek Harness writes the script and designs every scene. No CLI? An Ollama Cloud or OpenCode Go key lets the app run the director itself.
- **Scenes designed for each film.** Every 2D scene is laid out as its own page, with its own layout, type, colours and motion, and rendered in a hidden Chrome or Edge with the network cut off. Trailers, brand films and music videos can go to Blender for 3D shots (slower, in beta).
- **The Editor.** Every production opens on a timeline with Shots, Text, Voice, Music and SFX tracks. Edit by hand or ask the agent in words, and the cut saves itself.
- **Variants and remakes.** Turn one finished video into a batch of variants, or rebuild a reference video shot by shot with your own material.

### Sound and voice

- **Local voices.** Narration from Piper, the voice built into macOS or Windows, or your own voices from 1AudioTool (needs 1AudioTool Pro). ElevenLabs is optional. The director picks a voice from what your computer has and never picks a paid one on its own.
- **Sound placed from the scene.** Effects and ambience come from what happens on screen, drawn from 84 procedural recipes and 30 palettes. The mix is mastered to -14 LUFS for social and product videos or -16 LUFS for long-form, with a -1.0 dBTP ceiling.

### Your own footage

- **Video Editor.** Import recordings and cut them with a pacing profile: short vertical, conversational, essay or story. Speaker detection colours and names captions per person, and nothing about voices or faces leaves your computer.

### Agents, checks and delivery

- **An MCP server for your agent.** Connect Claude Code, Codex, Cursor, Gemini CLI, OpenCode, VS Code, Claude Desktop or any MCP client in **Settings → MCP access**. Each connection has its own preset, scope, expiry and token, which you can revoke at any time. Runs over MCP stop at the script, the animatic and the final cut until you approve.
- **Checked before it is done.** The master is checked for aspect ratio, loudness and peak, and unintended black frames. Text that runs off the frame or is too small to read on a phone sends a scene back to the director.
- **Normal files out.** A final MP4, an animatic, a storyboard PDF, SRT captions, an FCP7 XML edit list and a manifest that records where every asset came from.
- **Private by default.** Productions stay on your disk. Provider keys live in the macOS Keychain, the Windows Credential Manager or the Linux keyring, and never reach the director CLI.
- **Part of the StoicSoft suite.** 1VideoTool can make a 1MarketingTool campaign's episodes (Beta) and connects to 1AudioTool in one click.

## Screenshots

<p align="center"><img src="images/screenshots/01-home-composer.jpg" alt="The Home screen: the What are we making? box with a prompt for a 30-second explainer about tides, chips for Auto picked · Explainer · 16:9 · 30s, Attach, Agent and Claude Code directs it, a Direct it button, the Preview first switch, and three written films below" width="100%"></p>
<p align="center"><sub><b>Describe the video.</b> Auto picks the kind, the frame and the length, and Preview first drafts it with text cards and a scratch voice at no render cost.</sub></p>

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/02-editor.jpg" alt="The Editor after a Preview first draft: six scenes listed on the left, a text-card preview of scene 2, the agent box with suggestions such as Make it shorter, and Shots, Text, Voice, Music and SFX tracks below" width="380"><br><sub><b>The Editor.</b> Every production opens on a timeline; edit by hand or ask the agent in words, and the cut saves itself.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/03-render-full-video.jpg" alt="The Render full video sheet over the Editor, with Quality set to Full and a summary of about 6 minutes, 6 scenes and a Local cost" width="380"><br><sub><b>Render full video.</b> Before anything spends, the sheet shows how long the render takes, how many scenes it makes and what it costs.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/04-script-gate.jpg" alt="The Agent log with a Claude Code run waiting at the Script ready gate: six numbered script lines, Checks passed 18 of 18, and Approve and Request changes buttons" width="380"><br><sub><b>Approve as it goes.</b> With Ask at gates on, the director stops at the script, the animatic and the final cut until you approve or ask for changes.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/05-1marketingtool-pairing.jpg" alt="A Windows window with the dialog 1MarketingTool wants to connect, marked Beta, a Not verified: unsigned app warning above the program path, what it will be able to do, and Don't allow and Allow buttons" width="380"><br><sub><b>1MarketingTool pairing (Beta).</b> You allow the connection the first time 1MarketingTool asks for a campaign's episodes, and can end it in Settings → MCP access.</sub></td>
  </tr>
</table>

## Updates

1VideoTool updates itself. It reads `latest.json` from the latest published release and verifies each update's `.sig` signature before installing; an update whose signature doesn't match is refused. On macOS the update is the `.app.tar.gz` for your chip, on Windows the setup `.exe`, and on Linux the AppImage or the .deb.

Since 0.21.0, a new version downloads in the background and installs when you quit. Turn this off with **Download updates automatically** in **Settings → License → Updates**. Only a version your license covers downloads by itself. The Windows app, the AppImage and a Mac copy in a folder you can write to, such as Applications, update on their own. The .deb and a Mac copy run from the disk image wait for your click.

Only published releases are served; drafts are not.

## System requirements

- **macOS** 13 Ventura or later, on Apple silicon or Intel.
- **Windows** 10 or later, 64-bit.
- **Linux**, 64-bit Intel or AMD, Ubuntu 22.04 or a distribution as new.
- **FFmpeg**, which the app can install for you into its own folder, or point it at your own.
- **Google Chrome or Microsoft Edge** to render scenes (Chromium also works on Linux). Windows ships with Edge.
- **A director:** a coding CLI you are signed into, or an Ollama Cloud or OpenCode Go key.
- Optional: Blender for 3D shots (the app installs a managed Blender 4.5.3), 1AudioTool Pro for your own voices, and Runway, fal.ai, OpenRouter or ElevenLabs keys.

## Pricing

The free tier never expires and has no trial clock: 25 finished-video exports and 10 director runs, with output up to 1080p, 30 fps and 3 minutes. Delivered cuts get a two-second "Made with 1VideoTool" end card, on by default, which you can turn off. Your footage is never watermarked. Drafts, previews, takes, storyboards, captions, FCP7 XML and the manifest are never counted.

**Pro is one payment, not a subscription:** $29 for one device, $59 for three, $89 for five, on Mac, Windows or Linux. It removes the budgets, raises output to 4K, 60 fps and 10 minutes, and drops the end card. It includes 12 months of updates, and the build keeps working after that. Paste the key into **Settings → License**. StoicSoft bundle keys work too.

See [1videotool.com/pricing](https://1videotool.com/pricing) for bundles and the full comparison.

## Support

- **Bugs and requests:** [GitHub Issues](https://github.com/stoicsoft/1VideoTool-releases/issues)
- **Feedback:** [feedback.stoicsoft.com](https://feedback.stoicsoft.com)

---

<p align="center">Made by <a href="https://stoicsoft.com">StoicSoft</a> · This repository hosts installers and the update feed; the source code lives elsewhere.</p>
