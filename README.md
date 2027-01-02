# ChopNote

A quick capture notes app for Windows. Press `Ctrl+Shift+Space` in any app, save a thought, a screenshot, a link, some text or a recording, and go back to what you were doing. Each note is a plain Markdown file on your PC.

**[Download ChopNote 0.10.0 for Windows](https://github.com/iamHTV/chopnote/releases/download/v0.10.0/ChopNote_0.10.0_x64-setup.exe)** · [Android test version](#android-test-version) · [All versions](https://github.com/iamHTV/chopnote/releases) · [Tiếng Việt](#tiếng-việt)

Free, no account. Windows 10 and 11, 64-bit. 80.6 MB.

![ChopNote menu with Screenshot, Selected text, Clipboard, Link, Quick note and Recording, numbered 1 to 6](images/menu.webp)

## What you can save

| Press `Ctrl+Shift+Space`, then | To save |
|---|---|
| `1` | Part of your screen |
| `2` | The text you have selected |
| `3` | Things you copied earlier, one or several |
| `4` | The web page you are on, with its title |
| `5` | A quick note |
| `6` | A voice recording |

You can also:

- add tags with `#` and find notes by tag or by any word
- save into a folder in your Obsidian vault, or add to a daily note
- choose how files are named
- make your own templates in the app, or write them as Markdown files
- turn recordings into text on your PC. Vietnamese, English, Spanish, Italian and Portuguese are built in, other languages are a small download
- read the text in a screenshot on your PC, after downloading a small language pack
- connect AI to suggest titles and tags, summarize links and review your week (off until you connect it)
- use the app in English, Vietnamese, Simplified Chinese or Spanish

![Saved notes in ChopNote, grouped by day](images/saved-notes.webp)

## Install

1. Download and open `ChopNote_0.10.0_x64-setup.exe`. You don't need administrator rights.
2. The installer is not code-signed yet, so Windows may show a warning. If you downloaded the file from this page, select **More info**, then **Run anyway**.
3. Choose a folder for your notes, then press `Ctrl+Shift+Space`.

Each release lists a SHA-256 checksum so you can check the file.

**Updates:** from version 0.7.4, ChopNote shows a line in its window when there is a new version. Select **Update** and it downloads, installs and opens again. If you have 0.7.3 or older, download and run the newest installer once.

## Android test version

**[Download ChopNote 1.9.0 for Android](https://github.com/iamHTV/chopnote/releases/download/v0.10.0/ChopNote_1.9.0_android.apk)** (147.6 MB, Android 10 or later)

It writes the same Markdown files as the Windows app. So far we have tested it on an emulator, not on real phones, so expect some bugs and don't keep your only copy of something important in it.

Open the file on your phone and allow your browser to install apps when Android asks. The app does not update itself and has no sync of its own. To see the same notes on your PC, sync the folder with a tool such as Syncthing.

## Privacy

ChopNote has no server, no accounts, no ads and no tracking. Your notes, pictures and recordings stay in your folder unless you connect AI or add an API key. The Windows app uses the internet to:

- ask GitHub once a day if there is a new version, without sending your notes (you can turn this off in Settings → Appearance → Update)
- download a new version when you select **Update**
- download Microsoft WebView2 during setup if your PC doesn't have it
- download language packs or Whisper models when you ask for them
- send what an AI or API key task needs, straight to the provider you chose. For example, **Summarize link** sends the text of that page, and transcribing with an API key sends that recording. If you turn on automatic weekly review, last week's notes are sent once a week

The Android app goes online only to download speech models, or to send recordings you transcribe with your own API key.

## Problems and questions

[Open an issue](https://github.com/iamHTV/chopnote/issues) with your Windows or Android version, your ChopNote version and what you did before the problem. Issues are public, so leave out private notes. You can also write to [@htvXman on X](https://x.com/htvXman).

This repository holds the installers and release notes. The source code is not published here.

---

## Tiếng Việt

ChopNote là ứng dụng ghi chú nhanh cho Windows. Đang ở ứng dụng nào bạn cũng bấm được `Ctrl+Shift+Space` để lưu một ý nghĩ, ảnh màn hình, link, đoạn chữ hay ghi âm, rồi quay lại việc đang làm. Mỗi ghi chú là một file Markdown trên máy bạn.

**[Tải ChopNote 0.10.0 cho Windows](https://github.com/iamHTV/chopnote/releases/download/v0.10.0/ChopNote_0.10.0_x64-setup.exe)** · [Bản Android thử nghiệm](#bản-android-thử-nghiệm) · [Mọi phiên bản](https://github.com/iamHTV/chopnote/releases)

Miễn phí, không cần tài khoản. Chạy trên Windows 10 và 11, bản 64-bit. Nặng 80,6 MB.

![Menu ChopNote gồm Chụp vùng, Chữ bôi đen, Clipboard, Link, Ghi nhanh và Ghi âm, đánh số từ 1 đến 6](images/menu-vi.webp)

Ngoài việc lưu nhanh, bạn có thể:

- chuyển ghi âm thành chữ ngay trên máy, có sẵn tiếng Việt, Anh, Tây Ban Nha, Ý và Bồ Đào Nha
- đọc chữ trong ảnh chụp ngay trên máy, sau khi tải một gói nhỏ
- tạo template trong app hoặc viết bằng file Markdown
- nối AI để gợi ý tiêu đề, tag, tóm tắt link và tổng hợp tuần (tắt cho tới khi bạn nối)

### Cài đặt

1. Tải và mở `ChopNote_0.10.0_x64-setup.exe`. Bạn không cần quyền quản trị.
2. Bộ cài chưa được ký số nên Windows có thể hiện cảnh báo. Nếu bạn tải file từ trang này, bấm **More info** rồi **Run anyway**.
3. Chọn folder chứa ghi chú, rồi bấm `Ctrl+Shift+Space`.

**Cập nhật:** từ bản 0.7.4, ChopNote hiện một dòng trong cửa sổ khi có bản mới. Bấm **Cập nhật** thì app tải, cài rồi tự mở lại. Nếu đang dùng bản 0.7.3 trở về trước, bạn tải và chạy bộ cài mới nhất một lần.

### Bản Android thử nghiệm

**[Tải ChopNote 1.9.0 cho Android](https://github.com/iamHTV/chopnote/releases/download/v0.10.0/ChopNote_1.9.0_android.apk)** (147,6 MB, Android 10 trở lên)

App ghi ra file Markdown giống bản Windows. Tới giờ chúng tôi mới thử trên máy giả lập, chưa thử trên điện thoại thật, nên bạn có thể gặp lỗi. Đừng để bản duy nhất của thứ gì quan trọng trong app.

Mở file trên điện thoại và cho phép trình duyệt cài app khi Android hỏi. App chưa tự cập nhật và không tự đồng bộ. Muốn xem cùng ghi chú trên máy tính, bạn đồng bộ folder bằng một công cụ như Syncthing.

### Riêng tư

ChopNote không có máy chủ, không tài khoản, không quảng cáo và không theo dõi. Ghi chú, ảnh và ghi âm nằm trong folder của bạn, trừ khi bạn nối AI hoặc gắn API key. App Windows dùng mạng để:

- mỗi ngày hỏi GitHub một lần xem có bản mới không, không gửi ghi chú (tắt được trong Cài đặt → Giao diện → Cập nhật)
- tải bản mới khi bạn bấm **Cập nhật**
- tải Microsoft WebView2 lúc cài nếu máy chưa có
- tải gói ngôn ngữ hoặc model Whisper khi bạn bấm tải
- gửi phần cần cho việc bạn nhờ AI hoặc API key làm, đi thẳng tới nhà cung cấp bạn chọn. Ví dụ **Tóm tắt link** gửi chữ của trang đó, còn chuyển ghi âm bằng API key thì gửi bản ghi đó. Nếu bạn bật tự tổng hợp mỗi tuần, ghi chú tuần trước được gửi mỗi tuần một lần

App Android chỉ vào mạng để tải model giọng nói, hoặc gửi bản ghi âm bạn chuyển thành chữ bằng API key của mình.

### Báo lỗi và hỏi đáp

[Tạo một issue](https://github.com/iamHTV/chopnote/issues), ghi phiên bản Windows hoặc Android, phiên bản ChopNote và việc bạn làm trước khi gặp lỗi. Issue là công khai nên đừng gửi kèm ghi chú riêng tư. Bạn cũng có thể nhắn [@htvXman trên X](https://x.com/htvXman).
