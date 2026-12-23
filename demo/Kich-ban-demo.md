# KỊCH BẢN DEMO TRỰC TIẾP

**Hệ thống giám sát an toàn mạng tập trung (mô hình SOC thu nhỏ)**
pfSense + OpenVPN Zero-Trust + Suricata IDS + Wazuh SIEM + Telegram + Grafana

Trình tự: **Giới thiệu 4 giao diện → Kiểm soát truy cập → Truy cập CSDL liên tiếp → Quét nmap → Thay đổi web (FIM) → Thu hồi và cấp lại chứng chỉ staff01**

---

## CHUẨN BỊ (trước giờ demo 20 phút)

**Máy và mạng**
- Bật VM theo thứ tự: pfSense → wazuh-aio → endpoint. WAN pfSense có IP `192.168.159.182` (nếu trống: console chọn 8, gõ `dhclient em0`).
- VPN chạy ngay trên máy host, file .ovpn có `remote 192.168.159.182`. Ngắt VPN trên các máy khác.
- Dùng **trình duyệt riêng (Edge)** cho các tab VPN của staff01; các tab quản trị (Wazuh, pfSense, Grafana) mở bằng Chrome trên máy host qua mạng VMnet, không cần VPN.
- Tắt agent may_that nếu không muốn cảnh báo CVE.

**Tab mở sẵn (Chrome)**
1. Wazuh – Overview `https://10.10.0.10`
2. Wazuh – Threat Hunting (*Last 15 minutes*)
3. pfSense `https://10.10.0.1` – mở sẵn **System > Cert Manager**
4. Web nội bộ `http://10.20.0.11`
5. Grafana `http://10.20.0.11:3000` – dashboard *SOC - Tuong quan an ninh*
6. Telegram – bot SIEM

**Cửa sổ theo dõi alert trên wazuh-aio** (chạy suốt buổi):
```bash
sudo tail -f /var/ossec/logs/alerts/alerts.log | grep --line-buffered -E "Rule: 100007|Rule: 1000[0-9]{2} \(level ([5-9]|1[0-9])\)"
```

**Console endpoint** đăng nhập sẵn. **Notepad** chứa sẵn các lệnh bên dưới.

---

## PHẦN 1 · GIỚI THIỆU 4 GIAO DIỆN (khoảng 1 phút 30)

### 1.1. Wazuh – trung tâm giám sát (SIEM)
**Màn hình:** Overview → Threat Hunting.
> "Đây là Wazuh, trung tâm thu thập và phân tích log. Log từ tường lửa, IDS, VPN và các máy chủ được đưa về đây, chuẩn hóa thành các trường, đánh giá bằng luật, gắn kỹ thuật MITRE ATT&CK và gửi cảnh báo quan trọng qua Telegram."

Chỉ: số agent đang hoạt động, cảnh báo theo mức độ.

### 1.2. pfSense – tường lửa, VPN và IDS
**Màn hình:** Firewall > Rules > OpenVPN → Services > Suricata.
> "pfSense là tường lửa chia 3 vùng mạng: quản trị 10.10.0.0/24, máy chủ nội bộ 10.20.0.0/24 và VPN 10.8.0.0/24. Đây cũng là cổng VPN: mỗi người dùng có chứng chỉ riêng, IP cố định và chỉ được truy cập đúng tài nguyên của vai trò. Suricata chạy trên pfSense để phát hiện xâm nhập."

### 1.3. Web nội bộ – tài nguyên cần bảo vệ
**Màn hình:** `http://10.20.0.11`.
> "Đây là cổng thông tin nội bộ của nhân viên, chỉ truy cập được qua VPN. Thư mục web được Wazuh agent giám sát toàn vẹn file."

### 1.4. Grafana – màn hình tổng quan
**Màn hình:** dashboard Grafana.
> "Grafana đọc dữ liệu từ Wazuh để hiển thị tổng quan cho quản lý: cảnh báo theo thời gian, nguồn vi phạm Zero-Trust, top chữ ký IDS, trạng thái sao lưu log."

---

## PHẦN 2 · KIỂM SOÁT TRUY CẬP: STAFF CHỈ VÀO ĐƯỢC WEB (khoảng 1 phút)

**Thao tác:**
1. OpenVPN GUI → **staff01 → Connect**.
2. Cửa sổ theo dõi hiện: `Rule: 100007 ... 'OpenVPN: staff01 ket noi VPN tu ...'`
3. Trong **Edge**, lần lượt mở:

| Địa chỉ | Kết quả |
|---|---|
| `http://10.20.0.11` | **Vào được** – đúng quyền |
| `https://10.10.0.10` (Wazuh) | **Không vào được** |
| `https://10.10.0.1` (pfSense) | **Không vào được** |

> "Nhân viên staff01 đăng nhập VPN, hệ thống ghi nhận ngay ai đăng nhập nhờ decoder em viết cho log OpenVPN. Staff chỉ vào được web nội bộ. Vùng quản trị chứa SIEM và tường lửa hoàn toàn bị cô lập: VPN không cấp đường đi tới vùng này cho vai trò staff, nên nhân viên không thể chạm tới các hệ thống quản trị."

*(Lưu ý: hai địa chỉ quản trị bị cô lập ở tầng định tuyến nên không sinh cảnh báo – đây là điều bình thường; cảnh báo vượt quyền được thể hiện ở phần 3.)*

---

## PHẦN 3 · TRUY CẬP CSDL LIÊN TIẾP 10 LẦN (khoảng 1 phút)

**Thao tác:** PowerShell (đang kết nối staff01):
```powershell
1..10 | % { $c=New-Object Net.Sockets.TcpClient; $r=$c.BeginConnect("10.20.0.11",3306,$null,$null); $ok=$r.AsyncWaitHandle.WaitOne(300); "Lan $_ : " + $(if($ok -and $c.Connected){"MO"}else{"BI CHAN"}); $c.Close() }
```

**Kết quả cần chỉ:**
1. PowerShell: 10 dòng `BI CHAN`.
2. Cửa sổ theo dõi: nhiều **100018** → một **100019** (level 9).
3. Telegram: *"Nguoi dung VPN lien tuc truy cap vuot quyen (nghi do tham): 10.8.0.100"*.
4. Threat Hunting gõ `rule.id:100019` → mở alert: `data.srcip = 10.8.0.100`, `data.dstport = 3306`, `rule.mitre.id = T1046, T1021`.

> "Máy chủ web và CSDL nằm cùng vùng, nhưng staff chỉ được mở cổng web. Mỗi lần thử vào CSDL bị pfSense chặn và Wazuh ghi nhận; lặp 8 lần trong 60 giây thì luật tương quan nâng mức thành nghi dò thám và báo Telegram cho SOC."

---

## PHẦN 4 · QUÉT NMAP VÀO WEB (khoảng 45 giây)

**Thao tác:** PowerShell **Run as Administrator** (vẫn kết nối staff01):
```powershell
nmap -sV -sC -p 80 10.20.0.11
```

**Kết quả cần chỉ:**
1. Cửa sổ theo dõi: **100011 / 100009** – *Suricata ... ET SCAN Nmap Scripting Engine User-Agent Detected, nguon 10.8.0.100*.
2. Tab **MITRE ATT&CK**: T1595, T1046.

> "Dù staff có quyền vào web, khi dùng công cụ dò quét, Suricata vẫn nhận diện được qua nội dung gói tin. Zero-Trust không chỉ chặn ở tường lửa mà còn giám sát hành vi bên trong kết nối được phép."

**Tương quan (nếu còn thời gian):** Threat Hunting gõ `data.srcip:10.8.0.100 or data.src_ip:10.8.0.100` → thấy chuỗi 100007 → 100018 → 100019 → 100011 của cùng một người.

---

## PHẦN 5 · THAY ĐỔI WEB TRÊN ENDPOINT – FIM (khoảng 45 giây)

**Thao tác:** console endpoint (dùng **ngoặc đơn**):
```bash
echo '<!-- demo FIM -->' | sudo tee -a /var/www/company/index.html
```

**Kết quả cần chỉ:**
1. Cửa sổ theo dõi: **100030** (level 12) – *Trang web bi thay doi trai phep (nghi deface): /var/www/company/index.html*.
2. Telegram nhận cảnh báo.
3. Threat Hunting `rule.id:100030` → mở alert: `syscheck.path`, hash trước/sau.

> "Giả sử kẻ tấn công sửa trang web. Wazuh agent giám sát toàn vẹn thư mục web, phát hiện thay đổi, cảnh báo mức cao kèm kỹ thuật T1491."

*(Sau buổi: `sudo sed -i '/demo FIM/d' /var/www/company/index.html`)*

---

## PHẦN 6 · THU HỒI VÀ CẤP LẠI CHỨNG CHỈ STAFF01 (khoảng 1 phút 30)

> "Sau khi phát hiện staff01 có hành vi dò thám, quản trị viên xử lý bằng cách thu hồi chứng chỉ VPN."

### 6.1. Thu hồi
1. Ngắt VPN staff01 (đóng Edge trước).
2. pfSense: **System > Cert Manager > Certificate Revocation** → sửa CRL của **Lab-CA** (biểu tượng ✏).
3. Mục *Choose a certificate to revoke*: chọn **staff01**, Reason **Key Compromise** → **Add** → Save. (pfSense tự khởi động lại OpenVPN server để áp dụng.)
4. OpenVPN GUI → **staff01 → Connect** → **thất bại**.

**Kết quả cần chỉ:** cửa sổ theo dõi **100001** – *OpenVPN: xac thuc that bai/chung chi bi thu hoi: staff01*; Telegram báo.

> "Chứng chỉ bị thu hồi có hiệu lực ngay, mọi lần cố kết nối lại đều bị từ chối và bị ghi nhận."

### 6.2. Cấp lại chứng chỉ mới
1. pfSense: **System > Cert Manager > Certificates > Add/Sign**:
   - Method: **Create an internal Certificate**
   - Descriptive name: `staff01-v2`
   - Certificate authority: **Lab-CA**
   - Common Name: **`staff01`** (giữ nguyên CN để IP cố định và luật tường lửa vẫn áp dụng)
   - Certificate Type: **User Certificate** → Save.
2. **VPN > OpenVPN > Client Export**: Host Name Resolution **Other**, Host Name `192.168.159.182` → ở dòng chứng chỉ **staff01-v2**, tải **Inline Configurations > Most Clients**.
3. OpenVPN GUI: xóa profile staff01 cũ (chuột phải → staff01 → *Remove*), **Import file** mới → Connect → **thành công**.
4. Cửa sổ theo dõi: **100007** – *staff01 ket noi VPN*; mở `http://10.20.0.11` vào được.

> "Chứng chỉ cũ bị vô hiệu theo số serial trong CRL; chứng chỉ mới cùng tên người dùng nên giữ nguyên IP cố định và quyền truy cập. Quy trình cấp lại không cần thay đổi cấu hình tường lửa."

---

## KẾT LUẬN (15 giây)

> "Hệ thống thực hiện trọn chuỗi: kiểm soát truy cập theo vai trò → thu thập log tập trung → phát hiện và tương quan → cảnh báo kèm MITRE → điều tra → xử lý bằng thu hồi chứng chỉ, và cấp lại khi cần."

---

## PHƯƠNG ÁN DỰ PHÒNG

| Sự cố | Xử lý |
|---|---|
| VPN không lên | Kiểm tra WAN pfSense có IP; dùng `dhclient em0` |
| 100019 không bắn | Chạy lại vòng lặp; chỉ có 100018 vẫn đủ minh chứng |
| Nmap không ra cảnh báo | Chuyển sang FIM, giải thích bằng ảnh KT-09 |
| FIM chậm | Làm tiếp phần 6, quay lại kiểm tra sau |
| Kết nối lại sau thu hồi vẫn vào được | Kiểm tra VPN server đang chọn đúng CRL (VPN > OpenVPN > Servers > Peer Certificate Revocation list) |
| Nhiều dòng "SURICATA STREAM" | Vô hại – gói TCP cũ khi đổi phiên VPN |
| Mọi thứ lỗi | Phát video quay sẵn |

**Nếu bị hỏi vì sao IP nguồn VPN là 192.168.159.1:**
> "Trong lab mọi kết nối đi qua NAT của VMware nên pfSense thấy địa chỉ gateway; khi triển khai thật đây là IP Internet của người dùng. Danh tính vẫn xác định chắc chắn nhờ tên chứng chỉ và IP VPN cố định."
