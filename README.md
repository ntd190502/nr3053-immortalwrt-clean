# ImmortalWrt 25.12 Clean + Aurora cho Viettel NR3053

Bản build **trắng tinh (Zero-Bloat)** dựa trên **ImmortalWrt 25.12 (Kernel 6.12.x + MediaTek SDK `mtwifi` / Dual PPE HNAT v4 / WARP WED v2.2)** cho **Viettel SDMC NR3053**.

## Tính năng cốt lõi
- **Mở khóa 100% phần cứng từ DTS/Kernel:**
  - USB 3.0 / 2.0 (`xhci@11200000` & `usb-phy@11e10000` = `okay`) + `kmod-usb3`, `kmod-usb-storage-uas`, `ext4/exfat/vfat`.
  - Tối ưu CPU Cortex-A53 (`-mcpu=cortex-a53+crypto+crc`) + ARMv8 Crypto Extensions + 64 hàng đợi QDMA TX + BBR.
  - `ramoops@42ff0000` (`pstore`) bắt sống log Kernel Panic / Watchdog reset.
- **Khóa trần Log RAM 10MB + Bảo vệ NAND:**
  - `logd` circular buffer `4096 KB` (`4MB`) + mount `tmpfs` độc lập `size=6M` tại `/tmp/log` = **10MB tối đa**.
  - Daemon `critlogd` lọc riêng sự cố sinh tử (`emerg/alert/crit`, OOM, UBI/ECC error, Thermal Hot, Crash-loop, `pstore`) ghi bền vững vào `/etc/critical_logs/` (xoay vòng `<= 1MB`).
- **Giao diện mặc định:** `luci-theme-aurora` + `luci-app-aurora-config` (bản mới nhất).
- **Công cụ tích hợp:**
  - Chuyển vai trò phần cứng 1 lệnh: `nr3053-role router` | `nr3053-role ap` | `nr3053-role status`.
  - Điều khiển GPIO 14 (`gpio-526`): `uci set system.@system[0].gpio14_mode='usb_5v'` hoặc `'fan_auto'` rồi `/etc/init.d/gpio14-ctl restart`.
  - Nút cứng `MESH`: Bấm nhả `< 2s` bật/tắt Stealth Night Mode LED; giữ `>= 5s` chụp snapshot chẩn đoán vào `/etc/critical_logs/manual-snapshot.log`.

## Cách nạp qua U-Boot
1. **Máy đã có U-Boot mod UBI/FIT:** Vào U-Boot Web Failsafe (`http://192.168.1.1`) -> Upload `*-squashfs-sysupgrade.itb`.
2. **Máy từ ROM gốc Viettel:** Nạp `nr3053-uboot-2025-dhcpd-webui-fip.bin` vào phân vùng `FIP`, khởi động lại vào U-Boot WebUI `192.168.1.1` -> Upload `*-squashfs-sysupgrade.itb`.
3. **Đang chạy ImmortalWrt:** `sysupgrade -n /tmp/*-squashfs-sysupgrade.itb`.
