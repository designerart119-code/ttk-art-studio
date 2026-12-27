# HƯỚNG DẪN CÀI & CHẠY `TTK ART STUDIO v0.2.2` TRÊN MÁY MAC

Gói **`TTK_ART_STUDIO_v0.2.2_MACOS.zip`** tương thích **Apple Silicon (M1 / M2 / M3 / M4)** và **Intel Mac**, xử lý giọng đọc **100% trên máy** sau 1 lần cài đặt duy nhất, **không cần GPU rời** (`VieNeu-TTS v3 Turbo ONNX int8` & `Kokoro-82M ONNX` chạy cực nhanh ngay trên CPU Apple Silicon — theo tài liệu VieNeu còn nhanh hơn MPS!).

## Yêu cầu chuẩn bị (1 lần)
- **macOS 12+**
- **Python 3.12** & **FFmpeg** (cài nhanh bằng [Homebrew](https://brew.sh)):
  ```bash
  brew install python@3.12 ffmpeg
  ```
- Dung lượng trống **~1 GB** trên ổ máy (dữ liệu runtime & model nằm gọn tại `~/Library/Application Support/TTK-Studio/`, **ngoài** Google Drive / iCloud).

## Các bước cài & chạy
1. **Giải nén** `TTK_ART_STUDIO_v0.2.2_MACOS.zip` (ví dụ vào `~/Applications/TTK_ART_STUDIO_v0.2.2/`).
2. **Mở Terminal tại thư mục vừa giải nén** và cấp quyền chạy 1 lần *(để macOS Gatekeeper không chặn script tải từ mạng/Drive)*:
   ```bash
   xattr -cr . && chmod +x *.command scripts/*.sh
   ./Cai_Va_Chay_TTK_Mac.command
   ```
   *(Lần đầu script tự tạo `venv`, cài `vieneu` + `kokoro-onnx` và tải ~470 MB model Apache 2.0 về `~/Library/Application Support/TTK-Studio/models/`, sau đó tự mở app tại `http://127.0.0.1:18760`.)*
   - *Không muốn cài 12 giọng tiếng Anh Kokoro?* Chạy `WITH_KOKORO=0 ./Cai_Va_Chay_TTK_Mac.command`.
3. **Đăng nhập** bằng tài khoản Google của bạn (cần mạng). Sau mỗi lần app kiểm tra tài khoản, bạn dùng offline được tối đa 7 ngày.
4. **Các lần sau**: chỉ cần nhấp đúp **`Chay_TTK_Mac.command`** (nếu macOS hỏi xác nhận → bấm chuột phải chọn **Open**).

## Ghi chú riêng cho macOS
- **Đường dẫn CapCut Mac tự nhận**: `~/Movies/CapCut/User Data/Projects/com.lveditor.draft`.
- **Cửa sổ app**: nếu máy có **Google Chrome** hoặc **Microsoft Edge**, app tự mở dạng cửa sổ ứng dụng (`--app`); nếu chỉ có **Safari**, app tự mở tab Safari tại `http://127.0.0.1:18760`.
- **Tích hợp sẵn**: logo **`TTK ART STUDIO`**, QR **Techcombank / VietQR / Napas 247** (mã chuyển khoản tự random `TTK######`), nghe thử tức thì trên từng thẻ giọng, **43/49 giọng AI thật** (`AI 48k` / `AI DSP` / `AI EN`).
- **Kiểm tra nhanh tự động**:
  ```bash
  ~/Library/Application\ Support/TTK-Studio/venv/bin/python tests/test_ttk_studio.py
  ```
