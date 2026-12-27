# MRPCS / ACE Environment Probe (Android NDK + Raw ARM64 SVC)

Ứng dụng kiểm thử môi trường Android (chạy trong sandbox `untrusted_app` như game thật), mô phỏng nhóm kỹ thuật phát hiện phía client trong hệ thống MRPCS / Tencent ACE (bỏ qua phần tự bảo vệ / obfuscation tự thân app).

## Các nhóm kiểm tra đã cài đặt
- **Ch.10 — Root, Kernel & System Interfaces (Raw ARM64 `svc #0`):** Quét 22 đường dẫn root/framework bỏ qua `libc`, kiểm tra `/proc/self/mountinfo` (Magisk/KSU/APatch/SUSFS/overlay), `uname`, Verified Boot (`ro.boot.*`), SELinux Enforcing & context.
- **Ch.6 & Ch.11 — Maps, Injected Modules & External Processes (Raw `svc #0`):** Quét `/proc/self/maps` tìm thư viện inject, trang thực thi ẩn danh (`ANON-X`), `RWX`, `(deleted)`, đối chiếu chéo `dl_iterate_phdr` với `/proc/self/maps`, quét thread `/proc/self/task/*/comm`, `/proc/self/fd`, và cổng loopback Frida/ADB (`27042`, `27043`, `5555`).
- **Ch.7, Ch.8, Ch.9 — Code Integrity, Hook, Anti-Debug & Call Origin:** Kiểm tra prologue các hàm `libc` trọng yếu phát hiện ARM64 inline hook/BRK, so sánh trực tiếp byte `.text` của `libc.so` giữa RAM và file gốc trên đĩa qua raw SVC, kiểm tra `TracerPid`, `Seccomp`, độ trễ vòng lặp (`CLOCK_MONOTONIC`), và xác thực địa chỉ trả về (`__builtin_return_address`).
- **Ch.2, Ch.3, Ch.5 — Overlay, Virtual Display & Touch/Input:** Phát hiện màn hình ảo (`DisplayManager`), dịch vụ Accessibility, thiết bị nhập ảo (`uinput`/HID), và vùng chạm trực tiếp kiểm tra `FLAG_WINDOW_IS_OBSCURED` / `PARTIALLY_OBSCURED` / `FLAG_IS_GENERATED_GESTURE`.
- **Ch.12, Ch.13, Ch.16 — Device, Network & Native APK Signature:** Kiểm tra giả lập/cloud phone, đọc trực tiếp `APK Sig Block 42` từ `base.apk` trên đĩa qua raw SVC, kiểm tra VPN/HTTP Proxy/User CA (MITM), kiểm tra gói cài đặt & Xposed `ClassLoader`, và chuỗi chứng thực khóa phần cứng (`AndroidKeyStore` Key Attestation).

## Build APK bằng GitHub Actions
1. Giải nén và push toàn bộ thư mục dự án lên một repository GitHub (nhánh `main` hoặc `master`).
2. Vào tab **Actions** → workflow **Build MRPCS Probe APK** sẽ tự động chạy (hoặc bấm **Run workflow**).
3. Tải artifact **`mrpcs-probe-debug-apk`** để lấy file `app-debug.apk` cài trực tiếp lên máy Android ARM64.
