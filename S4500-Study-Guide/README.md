# 📚 Giáo trình Ôn tập SAP S/4HANA MM (Khóa S4500)
**Business Processes in SAP S/4HANA Sourcing and Procurement**

> Bộ tài liệu ôn tập song ngữ **Việt – Anh** bám sát 100% chương trình chính thức trên [SAP Learning (S4500)](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement), kết hợp **11 sơ đồ tóm tắt tiếng Việt độ phân giải cao** + **56 sơ đồ & ảnh chụp màn hình gốc từ SAP Learning** *(tổng 67 hình minh họa)*, kèm **ví dụ thực tế xuyên suốt cho từng bài học** (Case study *Công ty TNHH Xe đạp điện Việt Tech*), bút toán kế toán MM–FI, bản đồ Technical S/4HANA và câu hỏi tự kiểm tra ôn thi.

---

## 🗺️ Mục lục 9 Học phần (Units)

| Unit | Tên học phần (Course Unit) | Trọng tâm kiến thức | File học bài |
| :---: | :--- | :--- | :--- |
| **01** | **Understanding Navigation in SAP S/4HANA** | SAP Fiori Launchpad (3 loại App) vs SAP GUI, lệnh `/n`, `/o`, `F1/F4` | 👉 [01-Navigation-SAP-S4HANA.md](./01-Navigation-SAP-S4HANA.md) |
| **02** | **Processes and Enterprise Structure in Procurement** | Chu trình P2P 7 bước, 6 Đơn vị tổ chức, 3 mô hình Purchasing Org | 👉 [02-Processes-and-Enterprise-Structure.md](./02-Processes-and-Enterprise-Structure.md) |
| **03** | **Plain Procurement Process** | Tạo PO (`ME21N`) → Nhập kho GR (`MIGO 101`) → Hóa đơn (`MIRO`), 3-Way Match & Bút toán `GR/IR` | 👉 [03-Plain-Procurement-Process.md](./03-Plain-Procurement-Process.md) |
| **04** | **Master Data in Procurement** | Business Partner (`BP`), Material Master (`MM01`), Info Record (`ME11`), Valuation `S` vs `V` | 👉 [04-Master-Data-in-Procurement.md](./04-Master-Data-in-Procurement.md) |
| **05** | **Stock Material Compared with Consumable Material** | So sánh Lưu kho vs Tiêu dùng trực tiếp, Account Assignment (`K/A/P/F/U`), Valuated vs Non-Valuated GR | 👉 [05-Stock-vs-Consumable-Material.md](./05-Stock-vs-Consumable-Material.md) |
| **06** | **Self-Service Requisition** | Nhân viên tự mua hàng (Catalog/Free-Text), Flexible Workflow, Confirm Receipt of Goods | 👉 [06-Self-Service-Requisition.md](./06-Self-Service-Requisition.md) |
| **07** | **Advanced Transactions in Procurement** | Hợp đồng khung (`MK`/`WK`), Thứ tự Source Determination, `ME21N` + `MIGO` (101/102/122) + `MIRO` nâng cao | 👉 [07-Advanced-Transactions.md](./07-Advanced-Transactions.md) |
| **08** | **Automated Procurement Process** | Tự động hóa toàn phần: MRP Live (`MD01N`) → Auto PO (`ME59N`) → ERS (`MRRL`) | 👉 [08-Automated-Procurement-Process.md](./08-Automated-Procurement-Process.md) |
| **09** | **Reporting and Analytics** | Embedded Analytics (HANA + CDS Views), Procurement Overview App, T-Code báo cáo kinh điển | 👉 [09-Reporting-and-Analytics.md](./09-Reporting-and-Analytics.md) |
| **10** | **Technical Mapping (Bonus cho Dev)** | Tables S/4HANA (`MATDOC`, `PRCD_ELEMENTS`, `ACDOCA`), Join Keys, BAPIs/OData APIs, BAdIs, `OBYC` & Top 8 Lỗi Code | 👉 [10-Technical-Mapping-Tables-APIs-BAdIs.md](./10-Technical-Mapping-Tables-APIs-BAdIs.md) |

---

## 🏭 Hồ sơ Case Study Xuyên Suốt Tài Liệu
Để dễ liên kết kiến thức giữa các bài, mọi ví dụ trong 9 Unit đều dùng chung một doanh nghiệp giả lập nhất quán:
- **Công ty:** Công ty TNHH Xe đạp điện Việt Tech (`Client 100` / `Company Code 1010` / Tiền tệ `VND`)
- **Nhà máy & Kho:** `Plant 1010` (Nhà máy Hà Nội — `SLoc 101A` Kho Linh kiện, `SLoc 101B` Kho Thành phẩm) & `Plant 1020` (Kho HCM)
- **Tổ chức Mua hàng:** `POrg 1010`, `PGroup 001` (Chị Lan — Linh kiện), `PGroup 002` (Anh Nam — IT & VPP)
- **Nhà cung cấp:** `BP 100001` (Pin Minh Phát), `BP 100002` (VPP Thiên Long), `BP 100005` (Kim Khí Hùng Cường)
- **Vật tư:** `RM-PIN-48V` (Pin 48V), `RM-BANH-20` (Lốp xe 20"), `RM-OCVIT-M8` (Ốc vít M8)

---

## ⚡ Bảng Tổng hợp T-Code & Fiori App Cần Thuộc Lòng

| Nhóm nghiệp vụ | SAP GUI T-Code | SAP Fiori App tương ứng |
| :--- | :---: | :--- |
| **Master Data** | `BP` / `MM01` / `ME11` / `ME01` | *Manage Business Partner* / *Manage Product Master* / *Manage Purchasing Info Records* |
| **Yêu cầu mua (PR)** | `ME51N` / `ME52N` / `ME53N` | *Create Purchase Requisition* / *Process Purchase Requisitions* |
| **Hỏi giá (RFQ)** | `ME41` / `ME47` / `ME49` | *Manage RFQs* / *Compare Supplier Quotations* |
| **Hợp đồng khung** | `ME31K` / `ME32K` / `ME33K` | *Manage Purchase Contracts* |
| **Đơn mua hàng (PO)** | `ME21N` / `ME22N` / `ME23N` | *Manage Purchase Orders* / *Create Purchase Order - Advanced* |
| **Nhập / Xuất kho (IM)** | `MIGO` (101, 102, 122, 201, 311) | *Post Goods Receipt for Purchasing Document* / *Post Goods Movement* |
| **Hóa đơn (LIV)** | `MIRO` / `MIR7` / `MRBR` | *Create Supplier Invoice* / *Supplier Invoices List* |
| **Tự động hóa** | `MD01N` / `ME59N` / `MRRL` | *Schedule MRP Runs* / *Schedule Purchasing Document Creation* / *Schedule Supplier Invoice Jobs* |
| **Báo cáo** | `ME2N` / `MMBE` / `MB51` / `MB52` / `MB5S` | *Procurement Overview* / *Purchasing Spend* / *Monitor Purchase Order Items* |

---

## 🎯 Lộ trình Ôn bài Đề xuất (3 Ngày Nắm Trọn S4500)
1. **Ngày 1 (Nền tảng):** Học kỹ **Unit 01 → Unit 02 → Unit 03** (Hiểu luồng P2P, cấu trúc tổ chức, thuộc lòng cặp bút toán `GR` và `MIRO`).
2. **Ngày 2 (Dữ liệu & Nghiệp vụ cốt lõi):** Học **Unit 04 → Unit 05 → Unit 06** (Nắm chắc `BP`, tính được ví dụ giá `S` vs `V`, phân biệt Stock vs Consumable).
3. **Ngày 3 (Nâng cao & Tự động hóa):** Học **Unit 07 → Unit 08 → Unit 09** (Thuộc thứ tự Source Determination, 4 điều kiện Auto PO, 4 điều kiện ERS, và làm lại toàn bộ Quiz cuối mỗi bài!).
