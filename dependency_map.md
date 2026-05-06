# Risk Management & Critical Path (Giai đoạn NOW)

*Tài liệu phòng thủ (Defensibility) cuối cùng trong Investor Package, chứng minh khả năng execution và quản trị rủi ro của Founder trong 30 ngày tới.*

### A. 3 External Dependencies (Nguy cơ có thể "giết" dự án trong 30 ngày tới)

**1. Apple App Store / Google Play Review (Quy trình duyệt App)**
* **Worst-case scenario:** App bị reject sát ngày ra mắt do các quy định khắt khe của Apple về giao diện tối thiểu hoặc phát sinh lỗi crash bộ nhớ khi render 3D trên thiết bị của reviewer.
* **Plan B:** Deploy khẩn cấp phiên bản Web App (PWA) qua Vercel để user truy cập và trải nghiệm 3D trực tiếp trên trình duyệt Safari/Chrome mobile, hoàn toàn bỏ qua App Store.
* **Cost:** $0 (Vercel Free) + 3 ngày chuyển đổi cấu hình.

**2. Bản quyền Mô hình 3D (Sketchfab / CGTrader License)**
* **Worst-case scenario:** Bị report vi phạm bản quyền do dùng nhầm mô hình 3D dán nhãn "Non-commercial" (phi thương mại) vào một app có gắn link affiliate kiếm tiền, dẫn đến việc bị gỡ app và phạt tiền.
* **Plan B:** Lọc lại toàn bộ catalog, mua đứt license "Royalty Free" cho khoảng 20 mô hình 3D thiết yếu nhất để đảm bảo an toàn pháp lý tuyệt đối cho phiên bản MVP.
* **Cost:** ~$200 USD + 2 ngày rà soát lại dữ liệu.

**3. Giới hạn băng thông Cloud (Cloud Bandwidth Limits)**
* **Worst-case scenario:** App bất ngờ viral, lượng user tải hàng nghìn file mô hình 3D (5-10MB/file) làm vượt giới hạn băng thông miễn phí của Firebase/Vercel, gây sập server diện rộng ngay ngày ra mắt.
* **Plan B:** Nén ép toàn bộ file 3D (áp dụng định dạng `.glb` với thuật toán Draco) xuống mức < 1MB và định tuyến luồng tải file qua hệ thống Cloudflare CDN caching.
* **Cost:** $20/tháng (Cloudflare Pro) + 1 ngày cấu hình hệ thống.

---

### B. Critical Path (Chuỗi công việc cốt lõi cho NOW)

Dưới đây là 6 Tasks chính cho cột NOW. Những task được **Highlight màu cam** chính là **Critical Path** (Chuỗi công việc dài nhất và rủi ro cao nhất, sự chậm trễ của chúng sẽ làm trễ toàn bộ dự án).

```mermaid
graph TD
    T1["Task 1: Tuyển chọn & Tối ưu 50 mô hình 3D"]
    T2["Task 2: Build UI Khám phá Style Palette"]
    T3["Task 3: Build Tương tác 3D cốt lõi"]
    T4["Task 4: Gắn Bảng giá & Link Affiliate"]
    T5["Task 5: Test Memory Leak trên thiết bị thật"]
    T6["Task 6: Submit App Store & Play Store"]

    T1 -->|Blocking| T3
    T1 -->|Blocking| T4
    T2 -->|Blocking| T3
    T3 -->|Blocking| T5
    T4 -->|Blocking| T5
    T5 -->|Blocking| T6

    %% Định dạng Critical Path
    style T1 fill:#f96,stroke:#333,stroke-width:2px,color:#000
    style T3 fill:#f96,stroke:#333,stroke-width:2px,color:#000
    style T5 fill:#f96,stroke:#333,stroke-width:2px,color:#000
    style T6 fill:#f96,stroke:#333,stroke-width:2px,color:#000
    
    style T2 fill:#fff,stroke:#333,stroke-width:1px,stroke-dasharray: 5 5
    style T4 fill:#fff,stroke:#333,stroke-width:1px,stroke-dasharray: 5 5
```

**Phân tích Critical Path:**
`[T1] Chuẩn bị Data 3D` → `[T3] Build tính năng Kéo thả 3D` → `[T5] Tối ưu hóa Memory Leak` → `[T6] Submit App`.
*Lý do:* Không có mô hình 3D thì không thể code tính năng kéo thả. Có tính năng kéo thả xong thì rủi ro cao nhất nằm ở việc vỡ bộ nhớ điện thoại (Memory Leak) khi render 3D. Vượt qua bài test này mới có thể submit lên Store. Các task UI và Data Affiliate có thể làm song song và không nằm trên đường cản trở chính.
