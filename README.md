# Tammi eSIM — CX Audit, Customer Journey Map & Smart UX Prototype

Bộ tài liệu phân tích hành trình khách hàng (**Luồng Mua eSIM trên Tammi**), sơ đồ CJM 1 trang ngang, prototype tương tác theo nguyên tắc **Progressive Disclosure**, và skill tái sử dụng cho các luồng CX Tracking Log khác.

## Cấu trúc thư mục

```text
├── README.md
├── docs/
│   ├── bao-cao-cjm-luong-mua-sim-tammi.md   # Báo cáo CJM, Service Blueprint, Điểm đứt gãy & Tracking Log Audit
│   ├── so-do-cjm-luong-mua-sim-tammi.pdf    # Sơ đồ hành trình đầy đủ (1 trang ngang)
│   └── so-do-cjm-luong-mua-sim-tammi.html   # File nguồn HTML của sơ đồ PDF
├── prototype/
│   ├── index.html                           # Bản mới nhất (mở trực tiếp hoặc bật GitHub Pages)
│   ├── sim-package-prototype-v2.html        # Prototype Smart Progressive UX v2
│   └── sim-package-prototype.html           # Prototype bản gốc để so sánh
└── .agents/
    └── skills/
        └── cx-tracking-journey-audit/
            └── SKILL.md                     # Skill tái sử dụng cho Antigravity / Claude Code / Cursor
```

## Điểm nổi bật của giải pháp

1. **100% eSIM trực tuyến:** Loại bỏ SIM vật lý và giao hàng tận nơi; nhận mã QR trực tiếp qua App & Email sau khi hoàn tất eKYC.
2. **Bảo vệ kho số & tối ưu trải nghiệm giữ số:**
   - Thời gian giữ số **30 phút / phiên**.
   - Giới hạn **tối đa 3 lượt giữ số / phiên** để ngăn tool ôm số — hiển thị theo cơ chế *Progressive Disclosure* (ẩn ở lần đầu, nhắc nhẹ ở lần 2/3, chỉ bật thông báo chặn ở lần 3/3).
3. **Bắt buộc mua kèm gói cước:** Loại bỏ lựa chọn *"Chỉ mua SIM, chọn gói sau"*.
4. **Chính sách nhóm người trẻ (6–15 tuổi):**
   - Kiểm tra điều kiện tài khoản trước — tài khoản không đủ điều kiện sẽ **tự động ẩn chức năng**.
   - Mở rộng đối tượng sang **con, cháu, người thân (6–15 tuổi)**, tính chung hạn mức **tối đa 3 SIM / CCCD** của người đứng tên.
5. **Trang chủ thông minh theo Persona:**
   - **Chọn số yêu thích** (số đẹp, năm sinh, đầu số).
   - **Chọn gói cước trước** *(1 chạm: bật Bottom Sheet gợi ý số tiêu chuẩn → sang thẳng Thanh toán)*.
   - **Đơn đang chưa hoàn thiện**, **Kích hoạt eSIM**, **Icon giỏ hàng/đơn hàng** góc trên phải và **Yêu cầu hoàn tiền** xuất hiện đúng ngữ cảnh tại đơn lỗi/hủy.

## Cách xem nhanh Prototype

- Mở trực tiếp `prototype/index.html` trên trình duyệt (không cần cài đặt server).
- Hoặc sau khi upload lên GitHub, vào **Settings → Pages → Deploy from branch (`main`)**, sau đó truy cập `<username>.github.io/<repo>/prototype/`.

## Cách dùng Skill tái sử dụng

Thư mục `.agents/skills/cx-tracking-journey-audit/SKILL.md` tuân thủ chuẩn workspace skill. Chỉ cần giữ nguyên thư mục `.agents/` trong repo để AI Agent tự động nhận diện khi bạn audit các luồng còn lại (**Gói 4G/5G**, **ĐKTT**, **Xác thực TTTB**, **Đăng ký Internet**).
