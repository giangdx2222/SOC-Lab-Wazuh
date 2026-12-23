# SOC Lab – Hệ thống giám sát an toàn mạng tập trung

Đồ án tốt nghiệp ngành An toàn thông tin: xây dựng **mô hình SOC thu nhỏ** kết hợp **SIEM Wazuh**, **IDS Suricata** và **truy cập từ xa theo mô hình Zero-Trust** trên pfSense/OpenVPN.

<img width="1800" height="1220" alt="so-do-mang" src="https://github.com/user-attachments/assets/a2b62cf6-7b79-4423-8d5d-a08132ae75ca" />


## Kiến trúc

| Vùng | Dải mạng | Thành phần |
|---|---|---|
| Quản trị (LAN) | 10.10.0.0/24 | Wazuh 4.14 all-in-one (Manager, Indexer, Dashboard) – `10.10.0.10` |
| Máy chủ nội bộ (OPT1) | 10.20.0.0/24 | Web nội bộ (nginx), MariaDB, Grafana – `10.20.0.11` |
| VPN | 10.8.0.0/24 | OpenVPN, mỗi người dùng một chứng chỉ và IP cố định |
| Biên | WAN | pfSense CE 2.9 – tường lửa, cổng VPN, Suricata IDS |

**Vai trò VPN (Zero-Trust):**

| Vai trò | IP VPN | Quyền truy cập |
|---|---|---|
| admin01 | 10.8.0.50 | pfSense, Wazuh, máy chủ nội bộ |
| soc01 | 10.8.0.10 | Wazuh Dashboard, web nội bộ |
| dba01 | 10.8.0.20 | MariaDB |
| staff01 | 10.8.0.100 | Chỉ web nội bộ (cổng 80) |

## Chức năng chính

- **Thu thập log tập trung:** pfSense (filterlog, OpenVPN, Suricata) gửi syslog; máy chủ cài Wazuh agent (kênh mã hóa 1514).
- **Decoder tùy chỉnh** cho log pfSense không có hostname (`pf-nohost`, `ovpn-nohost`, `suricata-pfsense`).
- **Kiểm soát truy cập Zero-Trust:** quyền tối thiểu theo vai trò, mặc định chặn; phát hiện truy cập vượt quyền (100018) và tương quan nghi dò thám (100019).
- **Phát hiện xâm nhập:** Suricata trên pfSense, phân loại theo mức ưu tiên và tương quan theo nguồn (100008–100016).
- **Giám sát toàn vẹn file (FIM):** phát hiện thay đổi trái phép thư mục web (100030).
- **Xác thực VPN:** ghi nhận đăng nhập theo người dùng (100007), admin ngoài giờ (100005), chứng chỉ bị thu hồi (100001).
- **Ánh xạ MITRE ATT&CK** cho các luật tùy chỉnh.
- **Đánh giá lỗ hổng (CVE) và cấu hình (CIS)** bằng Vulnerability Detection và SCA.
- **Cảnh báo Telegram** và **dashboard Grafana** tổng quan.
- **Sao lưu log mã hóa GPG** định kỳ.

## Cấu trúc thư mục

```
├── docs/                 Báo cáo đồ án (PDF, DOCX) và sơ đồ mạng
├── wazuh/
│   ├── rules/            local_rules.xml – luật tùy chỉnh 1000xx
│   └── decoders/         local_decoder.xml – decoder cho pfSense
├── grafana/              Dashboard Grafana (datasource OpenSearch)
├── wazuh-dashboard/      Saved objects cho Wazuh Dashboard (.ndjson)
├── web/                  Cổng thông tin nội bộ (trang minh họa)
└── demo/                 Kịch bản demo trực tiếp
```

## Triển khai nhanh luật và decoder

Trên máy chủ Wazuh:
```bash
sudo cp wazuh/rules/local_rules.xml /var/ossec/etc/rules/local_rules.xml
sudo cp wazuh/decoders/local_decoder.xml /var/ossec/etc/decoders/local_decoder.xml
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
```
Kiểm thử từng dòng log bằng `sudo /var/ossec/bin/wazuh-logtest`.

## Bảng luật tùy chỉnh

| Rule | Mức | Mô tả | MITRE |
|---|---|---|---|
| 100001 | 8 | Xác thực VPN thất bại / chứng chỉ bị thu hồi | T1133, T1078 |
| 100005 | 10 | Admin kết nối VPN ngoài giờ | T1133 |
| 100007 | 3 | Người dùng kết nối VPN | – |
| 100008 | 12 | Cảnh báo Suricata nghiêm trọng nhắm vào SIEM | T1595, T1190 |
| 100009 | 5 | Dò quét / trinh sát | T1595, T1046 |
| 100015 | – | Nhiều cảnh báo IDS cùng nguồn | T1595 |
| 100018 | 5 | Người dùng VPN truy cập vượt quyền (gói SYN bị chặn) | T1046, T1021 |
| 100019 | 9 | Vượt quyền liên tục ≥ 8 lần/60 giây cùng nguồn | T1046, T1021 |
| 100002 / 100003 | – | SSH thành công / tạo tài khoản mới | T1078, T1136 |
| 100006 / 100004 | 5 / 10 | Đăng nhập MariaDB thất bại / brute-force | T1110 |
| 100030 | 12 | Thay đổi trái phép file web (deface) | T1491 |
| 100050 / 100051 | – | Sao lưu log thất bại / hoàn tất | T1490 |

## Lưu ý bảo mật

Repository **không** chứa khóa, chứng chỉ, tệp `.ovpn`, khóa GPG, token Telegram hay mật khẩu. Các giá trị này cần tự tạo khi dựng lại môi trường lab.

## Hạn chế và hướng phát triển

- Bổ sung MFA (FreeRADIUS + TOTP) cho OpenVPN.
- Wazuh Active Response tự động ngắt phiên VPN khi phát hiện dò thám.
- Truyền syslog qua kênh mã hóa (IPsec/TLS).
- Lưu khóa bí mật GPG ngoại tuyến, sao lưu theo nguyên tắc 3-2-1.

## Tác giả

Lê Tiến Trường Giang – Đồ án tốt nghiệp ngành An toàn thông tin, 2026.
