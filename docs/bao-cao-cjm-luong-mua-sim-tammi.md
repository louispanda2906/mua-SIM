# Báo cáo Customer Journey Map & Tracking Log Audit — Luồng Mua SIM (Tammi)

> **Nguồn dữ liệu:** *Thiết kế Tracking Log Hành Trình Khách Hàng Trên Tammi* — Mục **1. Luồng Mua SIM** (Trang 1–7, `Step 1` → `Step 8`, mã log `1.1` → `8.4`) + **Đề xuất mở rộng** từ [sim-package-prototype.html](file:///Volumes/Viettel/Trung%20T%C3%A2m%20Di%20%C4%90%E1%BB%99ng/P.MKT/CX%20Audit/Mua%20SIM/AI/sim-package-prototype.html) (nhánh **Mua cho bản thân vs Mua cho con 6–15 tuổi** & kiểm tra điều kiện SIM).
> **Mục tiêu:** (1) Làm rõ toàn bộ luồng hành trình khách hàng & hệ thống (CJM + Service Blueprint), (2) Đánh dấu các điểm đứt gãy / ma sát / điểm mù tracking log kèm mức độ nghiêm trọng, (3) Đề xuất cải thiện UX, quy trình và chuẩn hóa tracking log.

---

## 0. Tổng quan thông số luồng (Flow Spec Summary)

| Hạng mục | Thông tin chi tiết |
| :--- | :--- |
| **Tên luồng** | Luồng Mua SIM (Tammi — Trang 1–7) |
| **Tổng số giai đoạn (Step)** | **8 Step** (`Step 1` → `Step 8`), chia thành 4 cụm lớn trên sơ đồ |
| **Tổng điểm ghi log** | **92 điểm ghi log thực tế** *(97 dòng nếu tính cả 5 dòng tiêu đề nhóm: `5.1`, `6.3`, `6.4`, `6.5`, `6.6`)* |
| **Điểm vào (Entry points)** | Banner, tab chức năng, link tin nhắn (SMS), mã QR, tại cửa hàng *(riêng `Step 6` có thêm vào từ tra cứu đơn / link SMS hoàn thiện)* |
| **Sản phẩm & hình thức áp dụng** | **Chỉ bán eSIM** (100% Trực tuyến — bỏ SIM vật lý & không giao hàng tận nơi) · Trả trước / Trả sau |
| **Đối tượng khách hàng** | Cá nhân ≥ 16 tuổi (luồng chuẩn) · **Người trẻ 6–15 tuổi (con, cháu, người thân được giám hộ)** — *chỉ mở chức năng khi tài khoản đủ điều kiện chính sách* |
| **Điều kiện & ràng buộc nghiệp vụ** | • **Chỉ eSIM:** Thiết bị phải hỗ trợ eSIM (`1.10`)<br/>• **Bắt buộc mua kèm gói cước** (bỏ lựa chọn chỉ mua SIM không kèm gói)<br/>• **Điều kiện mở luồng người trẻ (6–15t):** Hệ thống check điều kiện tài khoản trước — không đủ điều kiện sẽ **không hiển thị chức năng**<br/>• **Giới hạn lượt giữ số** *(chống tool ôm số)*: tối đa **3 lượt giữ số / phiên** · mỗi phiên giữ số **30 phút** (`2.5–2.7`)<br/>• Mỗi CCCD được đăng ký tối đa **3 SIM** (tính chung cả SIM bản thân & SIM mua cho con/cháu/người thân) (`4.9–4.10`)<br/>• Video call **bắt buộc** với AI; NFC/VNeID theo cấu hình (`6.6.1`) |
| **Hệ thống tích hợp & bên thứ 3** | Lock server giữ số (30 phút & rate-limit lượt giữ) · Cổng thanh toán (TKG / Ví / Ngân hàng / QR) · OCR & Liveness AI · Chip NFC · VNeID · CSDL quốc gia về dân cư · SMS/OTP · Tổng đài Video call (**Stringee / VTS**) · Hệ thống đấu nối eSIM · Hoàn tiền tự động & **Hệ thống tiếp nhận Khiếu nại hoàn tiền (CSKH/Ticket)** |
| **Kết quả đầu ra (Exit / Outcome)** | **Thành công:** Đấu nối eSIM + Hiển thị QR (App/SMS/Email) + Hướng dẫn cài + Đánh giá (`7.1–7.5`)<br/>**Không hoàn tất:** Thoát giữa luồng / Để sau / Hủy đơn → Hoàn tiền tự động → **Khiếu nại hoàn tiền** nếu lỗi/quá SLA (`5.1.5`, `8.3–8.4`) |
| **Lưu ý bảo mật dữ liệu (PII)** | Đã ẩn: CCCD (`4.5`), Email (`4.7`), địa chỉ chi tiết (`4.11`). Cần bổ sung hash/mask: SĐT đăng nhập (`1.1`) |

### Bảng thống kê số bước & cấu trúc chi tiết từng Step

| Step | Tên giai đoạn | Dải mã log | Số điểm ghi log* | Mục tiêu chính / Cổng chuyển bước (Gate) | Nhánh rẽ chính |
| :---: | :--- | :---: | :---: | :--- | :--- |
| **Step 1** | Truy cập và chọn loại SIM | `1.1–1.11` | **11** | Xác định phiên, thiết bị/NFC, nguồn vào và chọn loại SIM để bấm Tiếp tục | Đơn chưa hoàn thiện (tiếp tục / hủy / tạo mới) · SIM vật lý vs eSIM |
| **Step 2** | Chọn số thuê bao | `2.1–2.10` | **10** | Khóa thành công 1 số thuê bao còn hạn giữ và bấm Tiếp tục | Trả trước / Trả sau · Khóa thành công / bị giữ / lỗi · Hết hạn giữ số |
| **Step 3** | Chọn gói cước | `3.1–3.9` | **9** | Chọn 1 gói cước phù hợp và bấm Tiếp tục | Lọc chu kỳ (`30/90/180` ngày) · Chọn từ danh sách hoặc màn chi tiết |
| **Step 4** | Thông tin đơn hàng | `4.1–4.17` | **17** | Điền đủ thông tin, pass kiểm tra giới hạn 3 SIM/CCCD, tạo đơn & bấm Thanh toán | Trực tuyến (eSIM nhập email / SIM vật lý nhập địa chỉ) vs Tại cửa hàng (nhập CCCD) |
| **Step 5** | Thanh toán | `5.1.1–5.1.5` *(nhóm `5.1`)* | **5** *(6 dòng)* | Thanh toán thành công qua cổng hoặc lưu trạng thái chờ thanh toán | TKG / Ví / NH / QR · Thành công / Lỗi / Bấm *"Để sau"* |
| **Step 6** | Hoàn thiện thông tin | `6.1–6.7` *(nhóm `6.3–6.6`)* | **31** *(35 dòng)* | Hoàn tất định danh, đối soát dân cư, ký ĐT, OTP, Video call (nếu yêu cầu) | NFC / VNeID / AI · ≥16t vs 6–15t (người giám hộ) · Bắt buộc / Không bắt buộc Video call |
| **Step 7** | Đấu nối và nhận SIM | `7.1–7.5` | **5** | Đấu nối thành công, giao SIM/cấp QR eSIM và ghi nhận đánh giá | SIM vật lý (giao/nhận cửa hàng) vs eSIM (QR + hướng dẫn) · Lỗi đấu nối |
| **Step 8** | Quản lý đơn sau khi tạo | `8.1–8.4` | **4** | Tra cứu tiến độ, hủy đơn khi cần và xử lý hoàn tiền tự động | Tra cứu / Xem chi tiết / Hủy đơn / Hoàn tiền |
| | **Tổng cộng toàn luồng** | `1.1–8.4` | **92** *(97 dòng)* | | |

*\*Số điểm ghi log thực tế không bao gồm 5 dòng tiêu đề nhóm (`5.1`, `6.3`, `6.4`, `6.5`, `6.6`).*

---

## 1. Sơ đồ luồng hành trình tổng thể (1 màn hình ngang)

> **Chú thích màu sắc:**
> - **Xanh dương:** Truy cập & Chọn SIM/Số/Gói (luồng tiêu chuẩn)
> - **Xanh ngọc (viền đậm):** Nhánh **Mua cho con (6–15t)** & kiểm tra điều kiện SIM
> - **Tím:** Thông tin đơn & điều kiện phụ huynh / giới hạn
> - **Vàng cam:** Thanh toán
> - **Đỏ nhạt (viền đỏ đứt):** Vùng trọng yếu — dễ đứt gãy / ma sát cao
> - **Xanh lá:** Đấu nối & Nhận SIM (hoàn tất)
> - **Xám:** Quản lý đơn sau tạo / Hoàn tiền

```mermaid
flowchart LR
    classDef metaNode fill:#0F172A,stroke:#0F172A,stroke-width:2px,color:#FFFFFF
    classDef startNode fill:#E0F2FE,stroke:#0284C7,stroke-width:2px,color:#0C4A6E
    classDef selectNode fill:#EFF6FF,stroke:#2563EB,stroke-width:1.5px,color:#1E3A8A
    classDef kidNode fill:#ECFDF5,stroke:#059669,stroke-width:2px,color:#064E3B
    classDef orderNode fill:#F3E8FF,stroke:#7C3AED,stroke-width:1.5px,color:#4C1D95
    classDef payNode fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#78350F
    classDef riskNode fill:#FEE2E2,stroke:#DC2626,stroke-width:2.5px,stroke-dasharray: 5 3,color:#7F1D1D
    classDef verifyNode fill:#FFF7ED,stroke:#EA580C,stroke-width:1.5px,color:#7C2D12
    classDef doneNode fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
    classDef postNode fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A
    classDef noteNode fill:#FEF9C3,stroke:#CA8A04,stroke-width:1.5px,color:#713F12

    subgraph G1["1. Truy cập & Chọn mua  |  3 Step · 30 bước log (+ Trang chủ Hub)"]
        direction TB
        META["📊 TỔNG: 8 Step · 92 bước log · CHỈ BÁN eSIM<br/>Giữ số 30 phút/phiên · Giới hạn lượt giữ số (chống tool)<br/>Cá nhân (Chọn số / Chọn gói trước) & Cho con (6–15t)"]:::metaNode
        A0(["Trang chủ Mua eSIM<br/>Hạn mức 2/3 · Đơn tồn · Kích hoạt · Khiếu nại"]):::startNode
        A1{"Đơn chưa hoàn thiện?"}:::selectNode
        AWHO{"Check ĐK tài khoản → Mua cho ai?<br/>Bản thân / Con, cháu, người thân (6–15t)<br/>(Ẩn nếu TK không đủ ĐK)"}:::kidNode
        A2["Step 1: Kiểm tra máy hỗ trợ eSIM (11 bước)<br/>Chỉ bán eSIM · không giao hàng tận nơi"]:::selectNode
        A3["Step 2: Chọn & Khóa số (10 bước)<br/>TTL 30 phút · Giới hạn 3 lượt giữ/phiên"]:::riskNode
        AKID_CHK{"Check điều kiện<br/>eSIM đủ ĐK cho người trẻ?"}:::riskNode
        AKID_POOL["Kho số riêng (6–15t)<br/>Con, cháu, người thân · tính chung 3 SIM/CCCD"]:::kidNode
        A4["Step 3: Bắt buộc chọn gói cước (9 bước)<br/>Bỏ mua lẻ SIM · Đại trà (30/90/180d) · Gói KID"]:::selectNode
        N1["⚠️ Lưu ý:<br/>Chặn tool vượt giới hạn lượt giữ số;<br/>bắt buộc máy hỗ trợ eSIM; giữ số 30 phút"]:::noteNode

        META --> A0 --> A1
        A1 -- "Tạo mới / Hủy cũ" --> AWHO
        AWHO -- "Bản thân" --> A2 --> A3 --> A4
        AWHO -- "Cho con (6–15t)" --> AKID_CHK
        AKID_CHK -- "Đủ điều kiện" --> AKID_POOL --> A4
        AKID_CHK -. "Không đủ ĐK<br/>(gợi ý số/SIM khác)" .-> AWHO
        A2 -.-> N1
        A3 -.-> N1
        AKID_CHK -.-> N1
    end

    subgraph G2["2. Đặt đơn & Thanh toán  |  2 Step · 22 bước log"]
        direction TB
        B1["Step 4: Thông tin đơn eSIM (17 bước)<br/>100% Trực tuyến · Email nhận QR<br/>(Cho con: bố/mẹ đứng tên + năm sinh bé)"]:::orderNode
        B2["Kiểm tra điều kiện<br/>Tối đa 3 SIM / CCCD"]:::riskNode
        B3["Step 5: Thanh toán (5 bước)<br/>TKG / Ví / Ngân hàng / QR"]:::payNode
        N2["⚠️ Lưu ý:<br/>Chặn muộn 3 SIM/CCCD,<br/>khóa nút Thanh toán,<br/>khách bấm Để sau"]:::noteNode

        B1 --> B2 --> B3
        B2 -.-> N2
        B3 -.-> N2
    end

    subgraph G3["3. Hoàn thiện & Xác thực  |  1 Step · 31 bước log"]
        direction TB
        C1["Step 6: Xác thực eKYC<br/>NFC / VNeID / AI khuôn mặt<br/>(Cho con: CCCD bố/mẹ)"]:::riskNode
        C2["Đối soát CSDL dân cư<br/>& điều kiện thuê bao"]:::riskNode
        C3["Người giám hộ<br/>+ giấy chứng minh (6–15t)"]:::kidNode
        C4["Hồ sơ, ký ĐT & OTP"]:::verifyNode
        C5["Video call xác thực<br/>Stringee / VTS"]:::riskNode
        N3["⚠️ Vùng rủi ro nhất (31 bước):<br/>Ảnh mờ/lóa, thiếu NFC,<br/>timeout VNeID, rớt gọi<br/>(AI bắt buộc · NFC/VNeID tùy cấu hình)"]:::noteNode

        C1 --> C2
        C2 -- "Cho con (6–15t)" --> C3 --> C4
        C2 -- "Bản thân (≥16t)" --> C4
        C4 -- "Theo cấu hình" --> C5
        C1 -.-> N3
        C5 -.-> N3
    end

    subgraph G4["4. Nhận eSIM & Hậu mãi  |  2 Step · 9 bước log (+ Khiếu nại)"]
        direction TB
        D1["Step 7: Đấu nối eSIM (5 bước)<br/>Hiển thị QR (App/SMS/Email)<br/>+ Hướng dẫn cài eSIM"]:::doneNode
        D3(["Hoàn tất & Đánh giá"]):::doneNode
        D4["Step 8: Quản lý đơn (4 bước)<br/>Tra cứu / Hủy / Hoàn tiền tự động"]:::postNode
        D5["Khiếu nại hoàn tiền<br/>Tạo ticket đối soát CSKH (SLA 24h)"]:::riskNode
        N4["⚠️ Lưu ý:<br/>Lỗi đấu nối / quá SLA hoàn tiền<br/>→ cho gửi Khiếu nại hoàn tiền trực tiếp<br/>& mask SĐT đăng nhập (PII)"]:::noteNode

        D1 --> D3
        D1 -. "Lỗi / Hủy" .-> D4
        D4 -. "Hoàn lỗi / Quá SLA" .-> D5
        D5 -.-> N4
    end

    A1 -- "Tiếp tục đơn cũ" --> C1
    A4 --> B1
    B3 -- "Thành công" --> C1
    B3 -. "Để sau / Thoát" .-> D4
    C4 -- "Không bắt buộc VC" --> D1
    C5 -- "Duyệt" --> D1
    C5 -. "Rớt gọi (nhắc Push/SMS)" .-> C5

    style G1 fill:#F8FAFC,stroke:#93C5FD,stroke-width:1.5px
    style G2 fill:#FAF5FF,stroke:#C4B5FD,stroke-width:1.5px
    style G3 fill:#FFF7ED,stroke:#FDBA74,stroke-width:2px
    style G4 fill:#F0FDF4,stroke:#86EFAC,stroke-width:1.5px
```

> **Tóm tắt 5 vùng cần đặc biệt lưu ý trên sơ đồ:**
> 1. **Màn hình chọn đối tượng & Check điều kiện SIM cho con:** Tách rõ *Mua cho bản thân* và *Mua cho con (6–15 tuổi)* trước bước chọn số; **kiểm tra điều kiện SIM** ngay trước khi vào kho số riêng (chặn các SIM/số không đủ điều kiện, tránh KH chọn xong mới bị từ chối ở bước đăng ký/eKYC). Đồng thời nhắc chọn **SIM vật lý** nếu lắp đồng hồ định vị.
> 2. **Vùng chọn SIM & giữ số (Step 1–2):** Rủi ro chọn eSIM trên máy không hỗ trợ và mất số do hết hạn giữ số.
> 3. **Vùng tạo đơn & thanh toán (Step 4–5):** Bị chặn muộn bởi quy định tối đa `3 SIM/CCCD`, nút Thanh toán bị khóa thiếu giải thích, hoặc khách bấm *"Để sau"* bỏ quên đơn.
> 4. **Vùng xác thực eKYC & Video call (Step 6 — Nóng nhất):** Tỷ lệ rớt cao nhất do ảnh CCCD mờ/lóa, thiếu NFC, timeout VNeID, lệch CSDL dân cư và nghẽn hàng chờ Stringee/VTS *(nhánh cho con dùng CCCD bố/mẹ + giấy tờ giám hộ)*.
> 5. **Vùng hậu mãi & hoàn tiền (Step 7–8):** Khách đã trả tiền nhưng đấu nối lỗi, dẫn đến hủy đơn và cần kiểm soát chặt SLA hoàn tiền tự động.

---

## 2. Customer Journey Map & Service Blueprint theo từng Step

| Giai đoạn | Mã log | Hành động khách hàng (Frontstage) | Xử lý hệ thống & Backstage | Dữ liệu / Touchpoint chính | Trạng thái cảm xúc (giả định CX) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Step 1: Truy cập & chọn loại SIM** | `1.1–1.11` | Đăng nhập, mở chức năng, xử lý popup đơn dở dang, chọn SIM vật lý/eSIM, bấm kiểm tra hỗ trợ eSIM | Ghi nhận thiết bị/NFC/HĐH/vị trí, đếm tần suất đăng nhập, lấy danh sách đơn chưa hoàn thiện | App Tammi, popup đơn cũ, thiết bị/NFC | Trung tính → Hơi băn khoăn nếu máy không hỗ trợ eSIM |
| **Step 2: Chọn số thuê bao** | `2.1–2.10` | Lọc trả trước/trả sau, tìm đầu/đuôi số, cuộn xem, bấm chọn/đổi số, bấm Tiếp tục | Khóa (lock) số, đếm TTL giữ số, nhả số khi đổi/thoát/hết giờ, tổng hợp hành vi khóa số | Thanh tiến trình `2/4`, bộ lọc tìm số, lock server | Hào hứng → Căng thẳng nếu số bị giữ hoặc hết giờ |
| **Step 3: Chọn gói cước** | `3.1–3.9` | Lọc chu kỳ (`30/90/180` ngày), mở bộ lọc, bấm Xem thêm, xem chi tiết, chọn gói | Trả danh sách gói theo loại dịch vụ & bộ lọc chu kỳ | Màn danh sách & chi tiết gói | So sánh, cân nhắc giá/ưu đãi |
| **Step 4: Thông tin đơn hàng** | `4.1–4.17` | Chọn Trực tuyến/Cửa hàng, điền họ tên/CCCD/SĐT/email/địa chỉ/mã NV, xem cảnh báo 3 SIM/CCCD, bấm Thanh toán | Validate trường nhập, kiểm tra giới hạn 3 SIM/CCCD & đơn dở dang, tính phí, tạo đơn | Form dài, cảnh báo giới hạn, tóm tắt phí | Mệt mỏi nếu form dài hoặc bị chặn ở bước tạo đơn |
| **Step 5: Thanh toán** | `5.1–5.1.5` | Xem số tiền/giảm giá, chọn phương thức, chuyển sang cổng thanh toán hoặc bấm "Để sau" | Điều hướng cổng thanh toán, nhận callback kết quả/mã lỗi, quản lý hạn thanh toán | App Tammi ↔ Cổng thanh toán (tài khoản gốc/ví/NH/QR) | Lo lắng về trừ tiền/lỗi giao dịch |
| **Step 6: Hoàn thiện thông tin** | `6.1–6.7` | Vào từ app/SMS/cửa hàng; chọn NFC/VNeID/AI; chụp CCCD, quay khuôn mặt, quét NFC/VNeID; nhập người giám hộ (6–15t); ký ĐT; nhập OTP; gọi video call | OCR giấy tờ, liveness, so khớp mặt, xác thực chip NFC, đối soát CSDL dân cư, kiểm tra điều kiện, phân tuyến Stringee/VTS, gửi nhắc Push/SMS | Camera, NFC, app VNeID, CSDL dân cư, OTP, Video call | **Điểm ma sát cao nhất** — dễ nản, lo ngại bảo mật & rớt mạng |
| **Step 7: Đấu nối & nhận SIM** | `7.1–7.5` | Theo dõi nhận SIM hoặc quét QR eSIM, xem video hướng dẫn cài, chấm điểm hài lòng | Đấu nối thuê bao trên hệ thống, cập nhật trạng thái giao/nhận, gửi QR qua app/SMS/email | Màn kết quả, SMS/email QR, đơn vị giao hàng/cửa hàng | Kỳ vọng cao; thất vọng nặng nếu đấu nối lỗi hoặc khó cài eSIM |
| **Step 8: Quản lý đơn sau tạo** | `8.1–8.4` | Tra cứu danh sách/chi tiết đơn, hủy đơn nếu không muốn tiếp tục | Xử lý hủy đơn và hoàn tiền tự động | Màn quản lý đơn, hệ thống hoàn tiền | Muốn minh bạch tiến độ & hoàn tiền nhanh |

---

## 3. Đánh dấu điểm đứt gãy (Drop-off, Friction & Lỗ hổng Tracking Log)

### A. Điểm đứt gãy hành trình khách hàng (Customer & System Friction)

| Mức độ | Bước & Mã log | Điểm đứt gãy cụ thể | Nguyên nhân / Rủi ro chính |
| :---: | :--- | :--- | :--- |
| 🔴 **Critical** | **Step 6** (`6.2.4–6.2.12`) | **Rớt lớn tại eKYC (CCCD / Liveness / NFC / VNeID / CSDL dân cư)** | Ảnh mờ/lóa/thiếu góc (`6.2.4–6.2.5`); thiết bị không có NFC hoặc đặt chip sai vị trí (`1.2`, `6.2.9`); chuyển sang VNeID bị từ chối/timeout (`6.2.10`); lệch dữ liệu CSDL dân cư (`6.2.11`). |
| 🔴 **Critical** | **Step 6** (`6.6.1–6.6.5`) | **Nghẽn & rớt cuộc gọi Video call (Stringee/VTS)** | Thời gian chờ hàng đợi dài, bận/timeout (`6.6.3`), rớt cuộc gọi (`6.6.4`), KH không quay lại dù có nhắc Push/SMS (`6.6.5`). |
| 🔴 **Critical** | **Step 5** (`5.1.3–5.1.5`) | **Rơi đơn tại chuyển đổi sang cổng thanh toán** | Chuyển app/webview lỗi, callback chậm, hoặc KH chọn "Để sau" (`5.1.5`) rồi bỏ quên đến hết hạn thanh toán. |
| 🟠 **High** | **Step 4** (`4.9–4.10`, `4.14–4.16`) | **Chặn muộn điều kiện 3 SIM/CCCD & nút Thanh toán bị khóa** | KH đã mất công đi qua 3 bước đầu (`Step 1–3`) nhưng đến `4.10` mới bị chặn giới hạn 3 SIM/CCCD; hoặc không rõ thiếu trường nào nên thoát khi nút chưa sáng (`4.14–4.15`). |
| 🟠 **High** | **Step 2** (`2.5–2.7`) | **Mất số đã chọn do lỗi khóa hoặc hết thời gian giữ số** | KH bị tranh số (`2.5`), loay hoay chọn/đổi dẫn đến hết giờ giữ số (`2.7`), tạo cảm giác mất công và rời bỏ luồng. |
| 🟠 **High** | **Step 1** (`1.9–1.10`) | **Chọn eSIM trên máy không hỗ trợ / không kiểm tra** | `1.10` chỉ ghi nhận khi KH *chủ động* bấm Kiểm tra; nếu máy không có eSIM mà vẫn đi tiếp sẽ đứt gãy ở cuối luồng (`7.3–7.4`). |
| 🟡 **Medium** | **Step 3** (`3.1–3.7`) | **Quá tải lựa chọn gói cước (Choice overload)** | Không thấy nút phù hợp, phải lọc nhiều lần (`3.2–3.3`), bấm Xem thêm nhiều (`3.4`), hoặc đổi gói liên tục (`3.7`). |
| 🟡 **Medium** | **Step 6** (`6.3–6.5`) | **Nhánh người giám hộ (6–15t) & OTP** | Tải thiếu giấy chứng minh quan hệ (`6.3.2`), OTP không về/hết hạn phải gửi lại (`6.5.3–6.5.4`). |
| 🟡 **Medium** | **Step 7–8** (`7.1–7.5`, `8.3–8.4`) | **Lỗi đấu nối sau khi đã trả tiền & chậm hoàn tiền** | KH đã thanh toán (`Step 5`) & xong hồ sơ (`Step 6`) nhưng đấu nối lỗi (`7.1`), dẫn đến hủy đơn (`8.3`) và phụ thuộc hoàn tiền tự động (`8.4`). |

---

### B. Lỗ hổng & điểm mù trong bản thiết kế Tracking Log hiện tại

1. **Thiếu log riêng cho thao tác hủy/chỉnh sửa giữa luồng (Resume & Cross-session linking):**
   - `1.7–1.8` ghi nhận popup đơn chưa hoàn thiện, nhưng chưa thấy trường **`order_id` của đơn cũ được tiếp tục/hủy**, khiến khó nối phễu từ `Step 1` → `Step 6` khi KH quay lại sau nhiều ngày.
   - `6.1` có điểm vào (app/SMS/cửa hàng/tra cứu đơn) và `mã đơn`, nhưng **không có `mã đơn` ở `4.1`–`4.15` hoặc `session_id` xuyên suốt** ở toàn bộ `1.1` → `8.4` để ghép phiên (session stitching).
2. **Mâu thuẫn/thiếu đồng bộ thanh tiến trình & điều kiện nút:**
   - `2.1` ghi rõ thanh tiến trình `(2/4)`, nhưng `Step 3`, `Step 4`, `Step 5` không ghi trạng thái bước tiến trình tương ứng (nếu UI hiện 4 bước nhưng thực tế có 8 step sẽ gây hụt hẫng kỳ vọng).
3. **Thiếu tracking định lượng ở Step 4 & Step 5:**
   - `4.10` kiểm tra giới hạn chưa có **chi tiết ngưỡng đã dùng** (đang có 2/3 hay 3/3 SIM, bao nhiêu đơn dở dang) để phân biệt lỗi dữ liệu vs KH thật sự vượt hạn mức.
   - `5.1.4` có `thời gian xử lý`, nhưng **thiếu trạng thái "treo/pending"** khi KH thoát cổng thanh toán trước khi nhận callback (dễ bị đếm nhầm thành thất bại hoặc bỏ rơi).
4. **Thiếu tracking điểm rơi sau nhắc nhở (`6.6.5`):**
   - `6.6.5` ghi nhận gửi Push/SMS khi rớt video call, nhưng chưa có log **`khách mở thông báo / bấm link quay lại`** (`deep_link_opened`) nên không đo được hiệu quả kênh nhắc.
5. **Thiếu lý do từ chối chi tiết & liên kết `8.4` hoàn tiền:**
   - `7.1` đấu nối lỗi nhưng không có flag kích hoạt retry tự động hay chuyển thẳng sang CSKH/`8.4`.
   - `8.4` ghi nhận `số tiền hoàn; kết quả hoàn tiền` nhưng **thiếu `mã đơn`, `thời gian từ lúc hủy/lỗi đến lúc hoàn xong (SLA)`**, và **`mã lỗi ngân hàng/cổng`**.
6. **Rủi ro tuân thủ dữ liệu / chuẩn hóa event:**
   - Một số trường đã làm tốt việc ẩn PII (`4.5` không ghi số CCCD, `4.7` không ghi email, `4.11` không ghi địa chỉ), nhưng **`1.1` vẫn ghi "Số thuê bao đăng nhập" dạng thô** — nên bổ sung quy ước hash/mask khi đẩy sang công cụ analytics.

---

## 4. Gợi ý đề xuất ưu tiên (Quick Wins → Trung hạn)

### Ưu tiên P0 — Giảm rớt ngay ở điểm gãy Critical
1. **Kiểm tra sớm giới hạn 3 SIM/CCCD & thiết bị eSIM:**
   - Tự động đọc khả năng hỗ trợ eSIM từ `1.2` để cảnh báo ngay khi KH chọn eSIM (`1.9`), không đợi KH bấm `1.10`.
   - Với KH đã đăng nhập, kiểm tra nhanh hạn mức thuê bao (`4.10`) trước khi vào form dài ở `Step 4` (hoặc hiển thị ngay số suất còn lại trên `4.1`).
2. **Tối ưu chuyển đổi Video call (`6.6`) & eKYC (`6.2`):**
   - Hiển thị **số người đang chờ / thời gian chờ ước tính** trước khi bấm gọi (`6.6.2`), kèm tùy chọn **đặt lịch gọi lại**.
   - Hướng dẫn trực quan khung ảnh CCCD (chống lóa/mờ theo thời gian thực) và vị trí ăng-ten NFC theo đúng dòng máy (`1.2` → `6.2.2`).
3. **Cứu đơn thanh toán "Để sau" (`5.1.5`) & rớt Video call (`6.6.5`):**
   - Gửi nhắc đa kênh theo mốc thời gian trước khi hết hạn thanh toán/giữ số; gắn deep-link quay thẳng về đúng bước đang dở.

### Ưu tiên P1 — Chuẩn hóa thiết kế Tracking Log trước khi Dev implement
1. Bổ sung **bộ trường chung (Global Context)** cho toàn bộ event `1.1` → `8.4`: `session_id`, `flow_name`, `order_id` (từ `4.16` trở đi), `user_id_hashed` (hash SĐT thay vì lưu thô ở `1.1`), `platform`, `app_version`, `event_timestamp`.
2. Bổ sung các event/trường còn thiếu:
   - `1.8`: Thêm `resumed_order_id` / `cancelled_order_id`.
   - `4.10`: Thêm `current_active_sim_count`, `pending_order_count`.
   - `5.1.4`: Thêm trạng thái `pending_timeout` để tách bạch khỏi `failed`.
   - `6.6.5b`: Thêm event `video_call_reminder_clicked` (kênh Push/SMS, `order_id`, thời gian từ lúc nhắc đến lúc mở lại).
   - `7.1`: Thêm `auto_retry_count` và flag `need_refund`.
   - `8.4`: Thêm `order_id`, `refund_sla_minutes`, `refund_error_code`.
   - **Đề xuất bổ sung từ prototype nhánh "Mua cho con (6–15t)":**
     - `target_audience_selected`: `self` / `child_6_15` (tại màn *"Bạn muốn mua SIM cho ai?"*).
     - `kid_sim_eligibility_checked`: kết quả kiểm tra điều kiện SIM (`eligible` / `ineligible`), `reason_code`, `sim_pool`.
     - `kid_sim_ineligible_action`: hành động khi không đủ điều kiện (đổi số/SIM khác / quay về luồng tiêu chuẩn / thoát).
     - `kid_rescue_link_clicked`: khi KH đang ở kho đại trà bấm link chuyển sang kho SIM cho con.
3. Đồng bộ nhãn **thanh tiến trình** (ví dụ `Step 2/4` tại `2.1`) với đúng luồng màn hình thực tế để KH không bất ngờ khi phát sinh thêm bước thanh toán/eKYC.

### Ưu tiên P2 — Tối ưu trải nghiệm trung hạn
- **Step 2 (`2.7`)**: Gửi cảnh báo trước `30–60 giây` khi sắp hết giờ giữ số và cho phép bấm **Gia hạn nhanh 1 lần**.
- **Step 4 (`4.14–4.15`)**: Cho phép bấm nút Thanh toán ở mọi thời điểm và **tự cuộn + highlight trường còn thiếu** thay vì khóa nút (disabled) không giải thích.
- **Step 7 (`7.3–7.4`)**: Tách rõ hướng dẫn cài eSIM cho iOS vs Android dựa trên `1.3` ngay trên màn kết quả, giảm tỷ lệ gọi tổng đài hỗ trợ.

---

## 5. Bộ chỉ số (KPIs) đề xuất theo dõi trên Dashboard CX

| Phễu / Giai đoạn | Công thức / Chỉ số chính | Mã log dùng tính |
| :--- | :--- | :--- |
| Chuyển đổi tổng thể Mua SIM | `Tỷ lệ đơn hoàn tất hồ sơ & đấu nối / Phiên vào chức năng` | `6.7`, `7.1` / `1.6` |
| Tỷ lệ cứu đơn dở dang | `Số đơn tiếp tục từ popup / Số lần hiện popup` | `1.8` / `1.7` |
| Tỷ lệ rớt do khóa/hết hạn số | `Số phiên hết hạn giữ số hoặc lỗi khóa / Tổng lượt khóa` | `2.5`, `2.7` / `2.10` |
| Tỷ lệ hoàn tất Form & tạo đơn | `Số lần bấm Thanh toán tạo đơn thành công / Hiển thị màn 4.1` | `4.16` / `4.1` |
| Tỷ lệ thanh toán thành công | `Thanh toán thành công / Tổng lượt chuyển cổng` | `5.1.4` / `5.1.3` |
| Tỷ lệ pass eKYC theo phương thức | `Pass đối soát CSDL dân cư / Chọn phương thức (NFC/VNeID/AI)` | `6.2.11` / `6.2.3` |
| Tỷ lệ kết nối & duyệt Video call | `Duyệt thành công / Tổng lượt bấm gọi` | `6.6.4` / `6.6.2` |
| SLA hoàn tiền tự động | `Trung vị thời gian từ hủy đơn (8.3) đến hoàn tiền thành công (8.4)` | `8.3` → `8.4` |
