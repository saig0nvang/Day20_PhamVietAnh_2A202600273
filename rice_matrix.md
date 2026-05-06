# RICE Matrix & 2x2 Value-Effort
*(Trích xuất từ Phân tích Giá trị & Roadmap MVP)*

## 1. Bảng chấm điểm RICE (Giả định Reach = 10,000 users/quý)

| Tính năng | Reach (User/quý) | Impact (0.25-3) | Confidence (%) | Effort (Person-month) | RICE Score |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Khám phá "Style Palette"**<br>*(Curated catalog phân loại theo phong cách)* | 10,000<br>*(100% user mở app đều dùng)* | 2 (High) | 100% | 1 | **20,000** |
| **2. Tương tác 3D cốt lõi**<br>*(Upload ảnh, kéo thả, xoay, xóa 3D)* | 7,000<br>*(70% qua phễu onboarding)* | 3 (Massive) | 100%<br>*(Tech React Native/GL đã rõ)*| 2 | **10,500** |
| **3. Dự toán chi phí & Link Mua**<br>*(Hiển thị giá + redirect Affiliate)* | 3,000<br>*(30% chốt được bản thiết kế)*| 3 (Massive) | 100% | 1 | **9,000** |
| **4. AI Spatial Placement**<br>*(Tự động scale đồ qua on-device Depth map)*| 7,000<br>*(70% qua phễu onboarding)* | 3 (Massive) | 80%<br>*(Rủi ro sai số depth từ AI)* | 3 | **5,600** |
| **5. Style Quiz AI**<br>*(AI Chat/Quiz để tìm phong cách)* | 10,000<br>*(Out-of-scope MVP)* | 1 (Medium) | 50%<br>*(Chưa có data khách hàng training)*| 4 | **1,250** |

---

## 2. Ma trận 2x2 Value-Effort

*(Lưu ý: Trục Value trong ma trận tỷ lệ thuận với `Reach × Impact × Confidence`)*

```mermaid
quadrantChart
    title 2x2 Value-Effort Matrix - YourSpace MVP
    x-axis Low Effort --> High Effort
    y-axis Low Value --> High Value
    quadrant-1 STRATEGIC BET
    quadrant-2 QUICK WIN
    quadrant-3 FILL-INS
    quadrant-4 NON-STARTER
    Khám phá Style Palette: [0.16, 0.95]
    Tương tác 3D cốt lõi: [0.33, 0.98]
    Dự toán & Link Mua: [0.16, 0.50]
    AI Spatial Placement: [0.65, 0.80]
    Style Quiz AI: [0.85, 0.15]
```

### Đúc kết Quyết định Sản phẩm:
1. 🏆 **1 Quick Win (Làm trước): Khám phá Style Palette & Bảng Dự toán** (Effort thấp, Value cao, trực tiếp sinh doanh thu).
2. 🚀 **1 Strategic Bet (Moat dài hạn): AI Spatial Placement** (Wow factor, tạo rào cản công nghệ phòng thủ đối thủ).
3. 🚫 **1 Non-starter (Bỏ thẳng): Style Quiz AI** (Rủi ro data cao, không khả thi trong giai đoạn MVP bootstrap).
