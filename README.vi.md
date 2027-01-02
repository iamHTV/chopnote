<p align="center"><img src="images/banner-vi.webp" width="100%" alt="ChopNote: ghi chú nhanh, không rời việc đang làm. Menu có Chụp vùng, Chữ bôi đen, Clipboard, Link, Ghi nhanh và Ghi âm."></p>

<p align="center">
  <a href="https://github.com/iamHTV/chopnote/releases/download/v0.10.0/ChopNote_0.10.0_x64-setup.exe"><img src="images/nut-windows-vi.webp" height="48" alt="Tải ChopNote 0.10.0 cho Windows"></a>
  &nbsp;
  <a href="#bản-android-thử-nghiệm"><img src="images/nut-android-vi.webp" height="48" alt="Xem bản Android thử nghiệm"></a>
</p>

<p align="center">Miễn phí, không cần tài khoản. Windows 10 và 11, 64-bit, 80,6 MB.<br><a href="README.md">English</a> · <b>Tiếng Việt</b> · <a href="https://github.com/iamHTV/chopnote/releases">Mọi phiên bản</a></p>

## Một phím tắt, sáu kiểu ghi chú

Đang ở ứng dụng nào cũng được, bấm <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Space</kbd> rồi bấm một số. Gõ thêm một dòng nếu muốn, rồi bấm <kbd>Enter</kbd>.

<p align="center">
  <img src="images/luu-1-screenshot-vi.webp" width="32%" alt="1: Chụp vùng">
  <img src="images/luu-2-selected-text-vi.webp" width="32%" alt="2: Chữ bôi đen">
  <img src="images/luu-3-clipboard-vi.webp" width="32%" alt="3: Clipboard">
  <img src="images/luu-4-link-vi.webp" width="32%" alt="4: Link">
  <img src="images/luu-5-quick-note-vi.webp" width="32%" alt="5: Ghi nhanh">
  <img src="images/luu-6-recording-vi.webp" width="32%" alt="6: Ghi âm">
</p>

Mỗi ghi chú là một file Markdown trong folder bạn chọn, ví dụ folder trong vault Obsidian.

<p align="center"><img src="images/tim-lai-vi.webp" width="100%" alt="Cửa sổ Đã lưu, ghi chú xếp theo ngày, bên trái là loại và tag"></p>

## Dùng thêm khi cần

<p align="center">
  <img src="images/ghi-am-thanh-chu-vi.webp" width="32%" alt="Ghi âm thành chữ">
  <img src="images/doc-chu-trong-anh-vi.webp" width="32%" alt="Đọc chữ trong ảnh">
  <img src="images/template-vi.webp" width="32%" alt="Tự tạo template">
</p>

- **Ghi âm thành chữ** ngay trên máy, có sẵn tiếng Việt, Anh, Tây Ban Nha, Ý và Bồ Đào Nha.
- **Chữ trong ảnh chụp** copy và tìm lại được, sau khi tải một gói nhỏ.
- **Template** tạo ngay trong Cài đặt, app tự điền ngày, chữ bạn ghi và nhiều thứ khác.
- **AI không bắt buộc.** Nối vào thì app gợi ý tiêu đề, tag, tóm tắt link hoặc tổng hợp tuần. AI tắt cho tới khi bạn nối.

## Cài đặt

1. [Tải bộ cài](https://github.com/iamHTV/chopnote/releases/download/v0.10.0/ChopNote_0.10.0_x64-setup.exe) rồi mở ra. Bạn không cần quyền quản trị.
2. Bộ cài chưa được ký số nên Windows có thể hiện cảnh báo. Nếu bạn tải file từ trang này, bấm **More info** rồi **Run anyway**.
3. Chọn folder chứa ghi chú, rồi bấm <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Space</kbd>.

ChopNote tự báo khi có bản mới. Nếu đang dùng 0.7.3 trở về trước, bạn chạy bộ cài mới nhất một lần.

## Bản Android thử nghiệm

[Tải ChopNote 1.9.0 cho Android](https://github.com/iamHTV/chopnote/releases/download/v0.10.0/ChopNote_1.9.0_android.apk) (147,6 MB, Android 10 trở lên).

Tới giờ chúng tôi mới thử trên máy giả lập, chưa thử trên điện thoại thật. Bạn có thể gặp lỗi, nên đừng để bản duy nhất của thứ gì quan trọng trong app.

Mở file trên điện thoại và cho phép trình duyệt cài app khi Android hỏi. App ghi ra cùng kiểu file Markdown. App chưa tự cập nhật và không tự đồng bộ, nên bạn dùng một công cụ như Syncthing để xem cùng ghi chú trên máy tính.

## Riêng tư

Không máy chủ, không tài khoản, không quảng cáo, không theo dõi. Ghi chú nằm trong folder của bạn, trừ khi bạn nối AI hoặc gắn API key.

<details>
<summary><b>Khi nào ChopNote dùng mạng</b></summary>

<br>

- Mỗi ngày một lần, app hỏi GitHub xem có bản mới không và không gửi ghi chú. Tắt được trong Cài đặt → Giao diện → Cập nhật.
- App tải bản mới khi bạn bấm **Cập nhật**, tải gói ngôn ngữ hoặc model Whisper khi bạn bấm tải.
- Lúc cài, bộ cài tải Microsoft WebView2 nếu máy chưa có.
- Việc dùng AI hoặc API key gửi phần cần thiết thẳng tới nhà cung cấp bạn chọn. Ví dụ **Tóm tắt link** gửi chữ của trang đó, còn chuyển ghi âm bằng API key thì gửi bản ghi đó. Nếu bật tự tổng hợp mỗi tuần, ghi chú tuần trước được gửi mỗi tuần một lần.
- App Android chỉ vào mạng để tải model giọng nói, hoặc gửi bản ghi âm bạn chuyển thành chữ bằng API key của mình.

</details>

## Báo lỗi và hỏi đáp

[Tạo một issue](https://github.com/iamHTV/chopnote/issues), ghi phiên bản Windows hoặc Android, phiên bản ChopNote và việc bạn làm trước khi gặp lỗi. Issue là công khai nên đừng gửi kèm ghi chú riêng tư. Bạn cũng có thể nhắn [@htvXman trên X](https://x.com/htvXman).

<sub>Repo này chứa bộ cài và ghi chú phát hành. Mã nguồn không đăng ở đây.</sub>
