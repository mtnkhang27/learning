# Unit 09: Reporting and Analytics
*(Báo cáo & Phân tích Dữ liệu Thời gian thực trong SAP S/4HANA)*

> **Thuộc khóa học:** SAP S4500 — *Business Processes in SAP S/4HANA Sourcing and Procurement*  
> **Mục tiêu bài học:** Hiểu kiến trúc **SAP S/4HANA Embedded Analytics** (SAP HANA + CDS Views + Fiori), biết cách khai thác các **Analytical Apps**, bảng điều khiển **Procurement Overview Page**, và nhớ danh sách các T-Code báo cáo kinh điển trong SAP MM.

![Kiến trúc Báo cáo & Phân tích Thời gian thực trong SAP S/4HANA](./images/09-reporting-and-analytics.png)

---

## Bài 9.1: Using Analytical Apps (Sử dụng các Ứng dụng Phân tích)

### 1. Đột phá của S/4HANA Embedded Analytics là gì?
Trước đây (thời SAP ECC), muốn chạy báo cáo tổng hợp lớn thường phải đợi qua đêm đẩy dữ liệu (ETL) sang hệ thống kho dữ liệu riêng (SAP BW) vì sợ làm chậm hệ thống giao dịch.

Trong **SAP S/4HANA**, nhờ cơ sở dữ liệu trong bộ nhớ **SAP HANA In-Memory** (lưu trữ dạng cột), **giao dịch (OLTP) và phân tích (OLAP) chạy chung trên 1 cơ sở dữ liệu duy nhất**:
- **Tầng 1 — SAP HANA Database:** Dữ liệu gốc thời gian thực (bảng `EKKO`/`EKPO` cho PO, `MATDOC` cho Kho, `ACDOCA` cho Kế toán).
- **Tầng 2 — Virtual Data Model (CDS Views — Core Data Services):** Lớp mô hình dữ liệu ảo tính toán sẵn chỉ số KPI tức thời mà **không cần sao chép dữ liệu trùng lặp**.
- **Tầng 3 — SAP Fiori Analytical UI:** Hiển thị trực quan cho người dùng dưới các dạng:
  - **Smart Business KPI Tiles:** Ô gạch hiển thị ngay con số KPI màu xanh/vàng/đỏ trên Launchpad.
  - **Analytical List Page (ALP):** Kết hợp bộ lọc trực quan + Biểu đồ + Bảng chi tiết trên cùng 1 trang.
  - **Multidimensional Reports (Query Browser):** Kéo thả xoay chiều dữ liệu như Pivot Table Excel ngay trên web.
- **Triết lý "Insight-to-Action":** Không chỉ xem số liệu tĩnh — từ biểu đồ KPI, bạn bấm thẳng xuống (**Drill-down**) chứng từ gốc để sửa PO, nhắc NCC hoặc gia hạn hợp đồng ngay lập tức!

### 🖼️ Hình minh họa gốc từ SAP Learning (Bài 9.1 — Analytical Apps)

**Hình 26.1:** *Giao diện Purchasing Analytics Launchpad với các Smart Business KPI Tiles*  
![Giao diện Purchasing Analytics Launchpad với các Smart Business KPI Tiles](./images/sap-official/u09-26-using-analytical-apps-fig1.png)

**Hình 26.2:** *Ví dụ biểu đồ KPI Purchase Order Value lọc theo Nhà cung cấp và bấm xem chi tiết (Drill-down)*  
![Ví dụ biểu đồ KPI Purchase Order Value lọc theo Nhà cung cấp và bấm xem chi tiết (Drill-down)](./images/sap-official/u09-26-using-analytical-apps-fig2.png)

**Hình 26.3:** *Các tính năng tương tác trên Analytical App: Smart Filter, Facet Filter, Mini Tiles và Smart Chart*  
![Các tính năng tương tác trên Analytical App: Smart Filter, Facet Filter, Mini Tiles và Smart Chart](./images/sap-official/u09-26-using-analytical-apps-fig3.png)

### 💡 Ví dụ cụ thể (Bài 9.1)
> **Tình huống tại Công ty Việt Tech:** Cuối quý IV, Giám đốc Mua hàng muốn biết: *"Quý này công ty đã chi bao nhiêu tiền mua hàng, và bao nhiêu % bị mua lẻ ngoài hợp đồng khung (Off-Contract Spend)?"*
> 1. Giám đốc mở Fiori Analytical App ***Purchasing Spend*** (hoặc ***Off-Contract Spend***).
> 2. Bộ lọc trên cùng chọn: `Company Code = 1010`, `Timeframe = Q4/2026`.
> 3. Biểu đồ lập tức hiện ra theo thời gian thực (không cần đợi IT xuất báo cáo):
>    - Tổng chi tiêu Q4: **`18,5 tỷ VNĐ`**.
>    - **Off-Contract Spend = `22%` (`4,07 tỷ VNĐ`)** — báo màu **đỏ** (vượt ngưỡng mục tiêu 10%)!
> 4. Giám đốc bấm **Drill-down theo Material Group** → phát hiện nhóm **`L02 - Khung & Phanh xe`** chiếm tới `2,8 tỷ VNĐ` mua lẻ lặp đi lặp lại tới 14 lần từ cùng 1 NCC!
> 5. **Insight-to-Action:** Giám đốc giao ngay cho Chị Lan xúc tiến ký **Quantity Contract (`MK`)** cho nhóm `L02` để tiết kiệm 8–10% chi phí quý tới!

---

## Bài 9.2: Using the Procurement Overview App (Bảng điều khiển Tổng quan Mua hàng)

### 1. Procurement Overview Page là gì?
Thay vì phải mở 10 báo cáo rời rạc mỗi sáng, app ***Procurement Overview*** gom toàn bộ thông tin sống còn của một **Purchaser / Purchasing Manager** thành các **Thẻ (Cards)** tương tác trực quan trên **một màn hình duy nhất**, có thanh **Global Filter** ở trên cùng (lọc 1 lần theo Purchasing Group, Supplier, Plant → toàn bộ các thẻ bên dưới tự động cập nhật theo!).

### 2. Các Thẻ (Cards) chủ lực trên Procurement Overview App
1. **Monitor Purchase Requisition Items:** Danh sách PR chưa chuyển thành PO (sắp quá hạn cần xử lý gấp).
2. **Overdue Purchase Order Items:** Các đơn PO đã quá ngày giao hàng mà chưa thấy nhập kho (`GR`).
3. **Supplier Evaluation Scores:** Bảng xếp hạng điểm NCC tự động dựa trên lịch sử thực tế (Giao đúng hạn *Time Variance*, Giao đúng số lượng *Quantity Variance*, Giá *Price Variance*, Chất lượng).
4. **Purchasing Spend & Off-Contract Spend:** Theo dõi tổng ngân sách đã chi & tỷ lệ mua ngoài hợp đồng.
5. **Expiring Contracts / Contract Leakage:** Cảnh báo hợp đồng khung sắp hết hạn (VD: còn < 30 ngày) hoặc đã dùng hết > 90% hạn mức.
6. **Supplier Invoices Blocked:** Các hóa đơn đang bị chặn thanh toán do sai lệch giá/số lượng cần xử lý gấp.

### 💡 Ví dụ cụ thể (Bài 9.2 — Một buổi sáng làm việc của Chị Lan với Procurement Overview)
> **08:30 sáng tại Công ty Việt Tech:** Chị Lan mở Fiori App ***Procurement Overview***, lọc Global Filter `Purchasing Group = 001` (nhóm của chị). Chỉ trong **30 giây**, chị nắm trọn tình hình:
> 1. Thẻ **Overdue Purchase Order Items** hiện đỏ **`2 dòng`**: PO `4500000412` (Lốp xe 20 inch) trễ giao 2 ngày → Chị bấm thẳng vào dòng đó nhảy sang *Monitor Purchase Order Items* gửi Email thúc giục NCC.
> 2. Thẻ **Expiring Contracts** hiện cảnh báo **`Contract 4600000050`** (Hợp đồng Pin Minh Phát 5.000 cục) đã dùng `4.650 / 5.000` (đạt 93%) và còn 25 ngày hết hạn → Chị bấm vào thẻ để chuẩn bị gia hạn hợp đồng năm 2027.
> 3. Thẻ **Supplier Evaluation** cho thấy điểm giao đúng hạn (*On-Time Delivery*) của NCC *Đại An* tụt từ `92` xuống `68 điểm` trong tháng qua → Chị có ngay số liệu khách quan để họp đánh giá lại nhà cung cấp!

---

## Bảng Tra cứu Nhanh: Các Báo cáo SAP GUI Kinh điển trong MM
Song song với Fiori Embedded Analytics, khi đi làm thực tế bạn vẫn sẽ gặp rất thường xuyên các T-Code báo cáo danh sách (List Displays) này trên SAP GUI:

| T-Code | Tên báo cáo | Công dụng thực tế |
| :---: | :--- | :--- |
| **`ME5A`** | List Display of Purchase Requisitions | Tra cứu danh sách PR theo Plant, PGroup, trạng thái xử lý |
| **`ME2N`** / **`ME2L`** / **`ME2M`** | Purchasing Documents by Number / Vendor / Material | Tra cứu danh sách PO theo Số PO (`N`), theo NCC (`L`), theo Vật tư (`M`) |
| **`MMBE`** | Stock Overview | Xem tồn kho chi tiết 1 mã vật tư trên mọi Plant / SLoc (Unrestricted, QI, Blocked) |
| **`MB52`** | List of Warehouse Stocks on Hand | Xem tồn kho **hàng loạt** nhiều mã vật tư kèm giá trị tiền |
| **`MB51`** | Material Document List | Xem lịch sử nhập/xuất/chuyển kho theo thời gian & Movement Type |
| **`MB5S`** | Display List of GR/IR Balances | Đối chiếu các PO bị lệch giữa số lượng nhập kho (GR) và số lượng hóa đơn (IR) |
| **`MIR5`** | Display List of Invoice Documents | Tra cứu danh sách hóa đơn đã nhập qua `MIRO` |
| **`MRBR`** | Release Blocked Invoices | Xem và gỡ chặn thanh toán cho các hóa đơn bị Payment Block |

---

## 📝 Tóm tắt Ôn nhanh Unit 09
- **Embedded Analytics** chạy trực tiếp trên **SAP HANA** qua **CDS Views** (thời gian thực, không cần đẩy qua BW).
- **Procurement Overview App** là trung tâm chỉ huy cho Buyer/Manager với triết lý **Insight-to-Action** (từ KPI bấm thẳng xuống xử lý chứng từ).
- Nhớ bộ T-Code báo cáo hay dùng nhất: `ME2N/L/M` (PO), `MMBE` & `MB52` (Tồn kho), `MB51` (Lịch sử kho), `MB5S` (Lệch GR/IR), `MIR5` (Hóa đơn).

## ✅ Câu hỏi tự kiểm tra (Self-Check Quiz)
1. Lớp kỹ thuật nào trong SAP S/4HANA đóng vai trò cầu nối trực tiếp giữa cơ sở dữ liệu SAP HANA và các ứng dụng phân tích SAP Fiori để tính KPI theo thời gian thực?
2. Kế toán muốn kiểm tra danh sách các PO đã nhập kho (`GR`) nhưng **chưa có hóa đơn (`IR`)** (còn số dư trên tài khoản GR/IR) thì dùng T-Code nào trên SAP GUI?
3. Điểm ưu việt của **Procurement Overview App** so với báo cáo danh sách truyền thống là gì?

<details>
<summary>👉 Bấm để xem đáp án</summary>

1. **CDS Views (Core Data Services)** — thuộc Virtual Data Model (VDM).
2. **`MB5S`** (*Display List of GR/IR Balances*).
3. Tổng hợp nhiều chỉ số/cảnh báo quan trọng trên **1 màn hình duy nhất dạng Cards**, cập nhật thời gian thực, hỗ trợ lọc toàn cục (Global Filter) và cho phép **bấm xuyên xuống xử lý chứng từ ngay lập tức (Insight-to-Action)**.
</details>
