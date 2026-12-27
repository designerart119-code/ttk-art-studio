# TTK ART STUDIO

App đọc văn bản thành giọng nói AI, tiếng Việt và tiếng Anh, chạy ngay trên máy của bạn. Miễn phí.

*Vietnamese and English AI text-to-speech that runs on your own Windows PC or Mac.*

![Màn hình chính của TTK ART STUDIO](anh/man-hinh-chinh.png)

## Tải về

| Máy | File |
|---|---|
| Windows 10/11 | [TTK_ART_STUDIO_v0.2.2_PORTABLE.zip](../../releases/download/v0.2.2/TTK_ART_STUDIO_v0.2.2_PORTABLE.zip) |
| macOS 12 trở lên | [TTK_ART_STUDIO_v0.2.2_MACOS.zip](../../releases/download/v0.2.2/TTK_ART_STUDIO_v0.2.2_MACOS.zip) |

Bản Mac chưa được thử trên máy thật. Bạn gặp lỗi thì báo ở mục [Issues](../../issues) nhé.

## App làm được gì

- **43 giọng AI**: 25 giọng Việt, 12 giọng Anh (Mỹ, Anh) và 6 giọng trẻ em mô phỏng.
- **Đọc văn bản dài**, đọc cả lô file `.txt` hoặc `.srt`, ghép hội thoại nhiều vai.
- **Xuất WAV 48 kHz** đã cân âm lượng.
- **Từ điển phát âm** để sửa cách đọc tên riêng, từ viết tắt.
- **Nền sáng và nền tối.**
- **Đang thử nghiệm**: xuất draft CapCut kèm phụ đề, và nhân bản giọng. Nhân bản giọng bắt buộc có file đồng ý của chủ giọng và không nhận giọng trẻ em.

Không cần card đồ họa rời, app chạy được bằng CPU.

## Cài trên Windows

1. Cài Python 3.12 và FFmpeg nếu máy chưa có. Mở PowerShell rồi chạy lần lượt:

   ```powershell
   winget install Python.Python.3.12
   ```

   ```powershell
   winget install Gyan.FFmpeg
   ```

2. Tải file ZIP ở trên và giải nén.
3. Nhấp đúp `scripts\install_and_run_new_pc.bat`. Lần đầu máy cần mạng để tải khoảng 470 MB giọng đọc.
4. Đăng nhập bằng Google. Từ lần sau, bạn mở app bằng biểu tượng **TTK ART STUDIO** trên Desktop.

Hướng dẫn đầy đủ: [Windows](HUONG_DAN_CAI_MAY_MOI.md) · [Mac](HUONG_DAN_CAI_MAC.md)

## Dữ liệu của bạn

Văn bản, mẫu giọng và file âm thanh nằm trên máy bạn, app không gửi đi đâu. App chỉ dùng mạng để kiểm tra tài khoản, và dùng được khi mất mạng tối đa 7 ngày kể từ lần kiểm tra gần nhất.

App lưu những gì về tài khoản: xem [Chính sách riêng tư](CHINH_SACH_RIENG_TU.md).

## Tặng mình ly cafe

App miễn phí. Nếu thấy có ích, bạn có thể ủng hộ tùy tâm: bấm nút **Tặng mình ly cafe** ở góc phải dưới trong app.

## Bản quyền

© 2026 TTK ART STUDIO. Bạn được tải và dùng app miễn phí. Việc sửa đổi, phát hành lại hoặc bán lại cần được chủ app đồng ý.

App dùng các thành phần nguồn mở sau, mỗi thành phần giữ giấy phép riêng và được tải khi cài đặt:

- [VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS), giọng tiếng Việt, Apache 2.0
- [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) qua [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx), giọng tiếng Anh
- [MOSS-Audio-Tokenizer-Nano](https://huggingface.co/OpenMOSS-Team/MOSS-Audio-Tokenizer-Nano-ONNX), bộ giải mã âm thanh
