# Quy tắc giữ máy online cho bot/dịch vụ nghe nhóm chat

## Mục đích

Áp dụng cho các bot hoặc dịch vụ cần nghe nhóm chat liên tục (ví dụ: bot Zalo lắng nghe tin nhắn). Quy tắc đảm bảo dịch vụ **luôn chạy khi máy đã bật**, tự khởi động lại khi lỗi, và vẫn chạy khi chưa đăng nhập phiên người dùng.

## Các bước cấu hình (Linux, systemd user service)

### 1. Tạo file unit dịch vụ

Đặt file tại `~/.config/systemd/user/<ten-dich-vu>.service`:

```ini
[Unit]
Description=<mo-ta-dich-vu>
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=<duong-dan-thu-muc-du-an>
ExecStart=<lenh-khoi-dong>
Restart=always
RestartSec=10

[Install]
WantedBy=default.target
```

- `Restart=always` và `RestartSec=10`: dịch vụ tự chạy lại sau 10 giây khi thoát, kể cả khi thoát bình thường.
- `WantedBy=default.target`: để dịch vụ được kích hoạt cùng phiên người dùng.

### 2. Nạp lại cấu hình và bật dịch vụ

```bash
systemctl --user daemon-reload
systemctl --user enable --now <ten-dich-vu>
```

`enable` đảm bảo dịch vụ tự khởi động cùng máy. `--now` khởi động ngay.

### 3. Bật linger để chạy khi chưa đăng nhập

```bash
sudo loginctl enable-linger <user>
```

Nếu không bật linger, các dịch vụ user sẽ dừng khi người dùng đăng xuất hoặc khi máy khởi động lại mà chưa đăng nhập.

## Kiểm tra

```bash
systemctl --user is-enabled <ten-dich-vu>     # mong đợi: enabled
systemctl --user is-active <ten-dich-vu>      # mong đợi: active
loginctl show-user <user> -p Linger          # mong đợi: Linger=yes
systemctl --user status <ten-dich-vu>        # xem trạng thái và log gần nhất
journalctl --user -u <ten-dich-vu> -n 50     # xem log
```

## Lưu ý

- **Không để máy ngủ.** Nếu máy vào chế độ sleep/suspend/hibernate, dịch vụ sẽ ngừng nghe tin nhắn. Trên máy có systemd, có thể kiểm tra và tắt các target ngủ (thao tác cần quyền quản trị, làm một lần):
  ```bash
  sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
  ```
- Kiểm tra lại sau khi khởi động lại máy để xác nhận dịch vụ tự chạy.
- Không đưa thông tin nhạy cảm (ID nhóm, số điện thoại, token, mật khẩu) vào file unit công khai; dùng file môi trường riêng với quyền hạn chế, ví dụ `EnvironmentFile=<duong-dan-file-env>`.

## Ghi chú

Đây là quy tắc dùng chung, viết ở dạng mẫu. Thay các giá trị trong `<...>` bằng thông tin của từng dự án.
