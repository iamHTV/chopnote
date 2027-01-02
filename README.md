<p align="center"><img src="images/banner-en.webp" width="100%" alt="ChopNote: take quick notes without leaving what you're doing. The menu shows Screenshot, Selected text, Clipboard, Link, Quick note and Recording."></p>

<p align="center">
  <a href="https://github.com/iamHTV/chopnote/releases/download/v0.10.0/ChopNote_0.10.0_x64-setup.exe"><img src="images/nut-windows-en.webp" height="48" alt="Download ChopNote 0.10.0 for Windows"></a>
  &nbsp;
  <a href="#android-test-version"><img src="images/nut-android-en.webp" height="48" alt="Go to the Android test version"></a>
</p>

<p align="center">Free, no account. Windows 10 and 11, 64-bit, 80.6 MB.<br><b>English</b> · <a href="README.vi.md">Tiếng Việt</a> · <a href="https://github.com/iamHTV/chopnote/releases">All versions</a></p>

## One shortcut, six kinds of notes

Press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Space</kbd> in any app, then a number. Type a line if you like and press <kbd>Enter</kbd>.

<p align="center">
  <img src="images/luu-1-screenshot-en.webp" width="32%" alt="1: Screenshot">
  <img src="images/luu-2-selected-text-en.webp" width="32%" alt="2: Selected text">
  <img src="images/luu-3-clipboard-en.webp" width="32%" alt="3: Clipboard">
  <img src="images/luu-4-link-en.webp" width="32%" alt="4: Link">
  <img src="images/luu-5-quick-note-en.webp" width="32%" alt="5: Quick note">
  <img src="images/luu-6-recording-en.webp" width="32%" alt="6: Recording">
</p>

Each note is a plain Markdown file in a folder you choose, such as one in your Obsidian vault.

<p align="center"><img src="images/tim-lai-en.webp" width="100%" alt="The Saved window, with notes grouped by day and a list of types and tags"></p>

## More when you need it

<p align="center">
  <img src="images/ghi-am-thanh-chu-en.webp" width="32%" alt="Recordings become text">
  <img src="images/doc-chu-trong-anh-en.webp" width="32%" alt="Read text in images">
  <img src="images/template-en.webp" width="32%" alt="Make your own templates">
</p>

- **Recordings become text** on your PC. Vietnamese, English, Spanish, Italian and Portuguese are built in.
- **Text in screenshots** can be copied and searched, after a small download.
- **Templates** are made in Settings, with the date, your text and more filled in for you.
- **AI is optional.** Connect it to suggest titles and tags, summarize links or review your week. It is off until you connect it.

## Install

1. [Download the installer](https://github.com/iamHTV/chopnote/releases/download/v0.10.0/ChopNote_0.10.0_x64-setup.exe) and open it. You don't need administrator rights.
2. The installer is not code-signed yet, so Windows may show a warning. If the file came from this page, select **More info**, then **Run anyway**.
3. Choose a folder for your notes, then press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Space</kbd>.

ChopNote tells you when there is a new version. If you have 0.7.3 or older, run the newest installer once.

## Android test version

[Download ChopNote 1.9.0 for Android](https://github.com/iamHTV/chopnote/releases/download/v0.10.0/ChopNote_1.9.0_android.apk) (147.6 MB, Android 10 or later).

So far we have tested it on an emulator, not on real phones. Expect some bugs, and don't keep your only copy of something important in it.

Open the file on your phone and allow your browser to install apps when Android asks. The app writes the same Markdown files. It does not update itself and has no sync of its own, so use a tool such as Syncthing to see the same notes on your PC.

## Privacy

No server, no account, no ads, no tracking. Your notes stay in your folder unless you connect AI or add an API key.

<details>
<summary><b>When ChopNote uses the internet</b></summary>

<br>

- Once a day it asks GitHub if there is a new version, without sending your notes. You can turn this off in Settings → Appearance → Update.
- It downloads a new version when you select **Update**, and language packs or Whisper models when you ask for them.
- Setup downloads Microsoft WebView2 if your PC doesn't have it.
- AI and API key tasks send what they need straight to the provider you chose. For example, **Summarize link** sends the text of that page, and transcribing with an API key sends that recording. With automatic weekly review on, last week's notes are sent once a week.
- The Android app goes online only to download speech models, or to send recordings you transcribe with your own API key.

</details>

## Problems and questions

[Open an issue](https://github.com/iamHTV/chopnote/issues) with your Windows or Android version, your ChopNote version and what you did before the problem. Issues are public, so leave out private notes. You can also write to [@htvXman on X](https://x.com/htvXman).

<sub>This repository holds the installers and release notes. The source code is not published here.</sub>
