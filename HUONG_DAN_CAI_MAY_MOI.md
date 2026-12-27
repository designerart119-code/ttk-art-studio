# HƯỚNG DẪN CÀI & TEST `TTK ART STUDIO v0.2.2` TRÊN MÁY KHÁC

Gói `TTK_ART_STUDIO_v0.2.2_PORTABLE.zip` siêu gọn (không chứa `node_modules`, `models/`, `venv/`, file âm thanh rác hay database). Đã đóng gói sẵn **logo `TTK ART STUDIO`** (khóa cố định), **QR Techcombank VietQR** (mã chuyển khoản tự random `TTK######`).

## Yêu cầu máy Windows mới
- **Windows 10/11 (64-bit)**
- **Python 3.12+** *(chưa có: chạy `winget install Python.Python.3.12`)*
- **FFmpeg đầy đủ** *(chưa có: chạy `winget install Gyan.FFmpeg`)*
- **Dung lượng trống ~1 GB** tại ổ `C:\` (để lưu `%LOCALAPPDATA%\TTK-Studio\` — nằm **ngoài** Google Drive)
- **GPU NVIDIA không bắt buộc** (cả 2 engine **VieNeu-TTS v3 Turbo ONNX int8** và **Kokoro-82M ONNX** đều chạy mượt hơn real-time trên CPU, `0 MB` GPU VRAM!)

## Các bước cài & chạy test
1. **Giải nén** `TTK_ART_STUDIO_v0.2.2_PORTABLE.zip` vào một thư mục tùy ý (ví dụ `D:\TTK_ART_STUDIO\`).
2. **Cài đặt 1 lần duy nhất** (cần mạng lần đầu để tải `venv` + model Apache 2.0 ~470 MB):
   - Nhấp đúp **`scripts\install_and_run_new_pc.bat`**
   - *(Hoặc chạy PowerShell:* `powershell -ExecutionPolicy Bypass -File scripts\setup_engines_local.ps1 -WithKokoro` — *trên máy có GPU mạnh như RTX 3060 12 GB có thể thêm `-WithCuda`)*
   - Chờ tải xong ~2–5 phút; app sẽ **tự mở** tại `http://127.0.0.1:18760`.
3. **Đăng nhập** bằng tài khoản Google của bạn (cần mạng). Sau mỗi lần app kiểm tra tài khoản, bạn dùng offline được tối đa 7 ngày.
4. **Các lần sau**: nhấp đúp biểu tượng **TTK ART STUDIO** trên Desktop (bộ cài tự tạo). Đóng cửa sổ app là tắt: phần chạy ngầm tự dừng sau chưa đầy một phút, hoặc sau khi đọc xong batch đang chạy. App không mở được thì gửi file `%LOCALAPPDATA%\TTK-Studio\logs\app.log` cho nơi bạn nhận app. Chuyển thư mục app sang chỗ khác thì chạy lại `scripts\create_desktop_shortcut.ps1`.

## Checklist test nhanh trên máy mới
- [ ] Màn hình đầu tiên là **Đăng nhập bằng Google**; đăng nhập xong app mở ra, **`Tài khoản`** nằm góc phải dưới.
- [ ] Header hiện logo **`TTK ART STUDIO`**, pill xanh **`Offline Lock ON · 0 chặn`** và **`AI 48 kHz`**.
- [ ] Thử nhấn **`Hải Đăng`** *(tên cũ: Minh Quân Pro)*, **`Trúc Ly`**, **`Quốc Tuấn`** *(tên cũ: Mạnh Dũng)* → nghe giọng Việt AI thật ngay.
- [ ] Sang chip **`Trẻ em mô phỏng`** → nhấn **`Bé gái · Miền Bắc (Mô phỏng)`**.
- [ ] Sang chip **`English`** → nhấn **`Bella (US Female)`**, **`Adam (US Male)`** → nghe giọng Anh AI thật (**`AI EN`**).
- [ ] Bấm **`Tạo WAV 48 kHz`** → kiểm tra waveform, `-16 LUFS`, `TP <= -1.5 dBTP`, **`Tải WAV`**.
- [ ] Mở **`Thoại`** → ghép hội thoại đa vai + SRT → **`Xuất CapCut`** kiểm tra draft.
- [ ] Mở **`Tặng mình ly cafe`** góc phải dưới → kiểm tra QR Techcombank, bấm **`Đổi mã`** và **`Sao chép`**.
- [ ] *(Tùy chọn)* Chạy test tự động: `python tests\test_ttk_studio.py` (**28 test nền cô lập `HF_HUB_CACHE` + 5 test giọng AI thật tự bỏ qua nếu chưa cài model**).

## Nhận diện thương hiệu
- **Logo `TTK ART STUDIO`**: **khóa cố định** trong bản phát hành public (không thể thay thế qua giao diện hay API).
- **Tặng mình ly cafe**: thông tin chuyển khoản chỉ xem, không sửa được trong app.
