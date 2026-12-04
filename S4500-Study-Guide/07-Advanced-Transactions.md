# Unit 07: Advanced Transactions in Procurement
*(Các Giao dịch Nâng cao trong Mua hàng: Hợp đồng Khung, Source Determination & SAP GUI)*

> **Thuộc khóa học:** SAP S4500 — *Business Processes in SAP S/4HANA Sourcing and Procurement*  
> **Mục tiêu bài học:** Thành thạo chuỗi nghiệp vụ mua hàng chuyên sâu cho doanh nghiệp lớn: lập **Hợp đồng khung (Purchasing Contract)**, dùng **Source Determination** khi tạo PR, và làm chủ bộ 3 giao dịch nâng cao kinh điển (**`ME21N`**, **`MIGO`**, **`MIRO`**).

![Chuỗi Giao dịch Nâng cao: Hợp đồng Khung, Source Determination & SAP GUI](./images/07-advanced-transactions-contract-flow.png)

---

## Bài 7.1: Maintaining a Purchasing Contract (Quản lý Hợp đồng Khung)

### 1. Outline Agreements là gì? Phân biệt Contract vs Scheduling Agreement
Trong SAP MM, các thỏa thuận mua hàng dài hạn với NCC gọi là **Outline Agreements**, chia làm 2 nhánh:
- **Scheduling Agreement (Hợp đồng có lịch giao hàng):** Có sẵn các dòng lịch giao cụ thể theo ngày/tuần → Không cần tạo PO nữa, chỉ phát hành lịch giao (Delivery Schedule).
- **Purchasing Contract (`ME31K` / *Manage Purchase Contracts*):** Hợp đồng khung chốt **giá ưu đãi & tổng sản lượng/giá trị cam kết** trong 1 khoảng thời gian (VD: 1 năm), nhưng **KHÔNG chứa ngày giao hàng cụ thể**.
  - **Quantity Contract (Loại `MK`):** Cam kết mua theo **Tổng Số lượng mục tiêu** (*Target Quantity*).
  - **Value Contract (Loại `WK`):** Cam kết mua theo **Tổng Giá trị mục tiêu** (*Target Value*).
  - 👉 **Cách gọi hàng:** Mỗi khi cần giao hàng, Buyer tạo một PO tham chiếu số Contract → gọi là **Contract Release Order**. Hệ thống tự động trừ dần số lượng/giá trị đã gọi (tab *Release Documentation* trên Contract).

### 🖼️ Sơ đồ gốc từ SAP Learning (Bài 7.1 — Purchasing Contract)

**Hình 18.1:** *Sơ đồ tạo Hợp đồng khung (Contract) và phát hành Contract Release Order (PO)*  
![Sơ đồ tạo Hợp đồng khung (Contract) và phát hành Contract Release Order (PO)](./images/sap-official/u07-18-maintaining-a-purchasing-contrac-fig1.png)

### 💡 Ví dụ cụ thể (Bài 7.1)
> **Tình huống tại Công ty Việt Tech:** Năm 2026, Việt Tech ký hợp đồng khung cả năm với **Công ty Pin Minh Phát (`BP 100001`)** cam kết mua tổng cộng **5.000 cục Pin `RM-PIN-48V`** để được hưởng giá ưu đãi **`1.800.000 VNĐ/cục`** (rẻ hơn giá lẻ 2 triệu!).
> - Chị Lan mở `ME31K` (hoặc Fiori *Manage Purchase Contracts*):
>   - **Agreement Type:** **`MK`** *(Quantity Contract)* | **Supplier:** `100001` | **POrg:** `1010` | **PGroup:** `001`
>   - **Validity Period:** `01/01/2026` → `31/12/2026`
>   - **Item 10:** Material = `RM-PIN-48V`, **Target Quantity = `5.000 PC`**, Net Price = **`1.800.000 VNĐ`**, Plant = `1010`.
> - Bấm **Save** → SAP cấp số **Contract `4600000050`**. Lưu ý: Hợp đồng này **chưa yêu cầu Minh Phát giao cục pin nào cả**!

---

## Bài 7.2: Creating a Purchase Requisition with Source Determination (Tạo PR tự động tìm Nguồn cung)

### 1. Cơ chế Source Determination (Tự động tìm Nguồn cung)
Khi tạo PR trên `ME51N`, nếu tick vào ô **Source Determination**, SAP sẽ tự động quét hệ thống để tìm nguồn cung hợp lệ cho vật tư theo **thứ tự ưu tiên từ cao xuống thấp**:
1. **Quota Arrangement (`MEQ1`):** Phân bổ tỷ lệ % giữa nhiều NCC (VD: 70% NCC A, 30% NCC B).
2. **Source List (`ME01`):** Danh sách các nguồn cung được chỉ định (*Fixed*) hoặc bị chặn (*Blocked*) cho Plant.
3. **Outline Agreements:** Hợp đồng khung **Contracts (`MK`/`WK`)** hoặc Scheduling Agreements còn hiệu lực.
4. **Purchasing Info Record (`ME11`):** Bản ghi thông tin giá mua gần nhất.

### 🖼️ Hình minh họa gốc từ SAP Learning (Bài 7.2 — PR với Source Determination)

**Hình 19.1:** *Giao diện ME51N: Bật/tắt Document Overview và mở rộng/thu gọn vùng Item Detail*  
![Giao diện ME51N: Bật/tắt Document Overview và mở rộng/thu gọn vùng Item Detail](./images/sap-official/u07-19-creating-a-purchase-requisition--fig1.png)

**Hình 19.2:** *Màn hình nhập Purchase Requisition kèm Account Assignment trong ME51N*  
![Màn hình nhập Purchase Requisition kèm Account Assignment trong ME51N](./images/sap-official/u07-19-creating-a-purchase-requisition--fig2.png)

**Hình 19.3:** *Mẹo lưu và tải mẫu PR (Save As Template / Load From Template) để nhập liệu nhanh*  
![Mẹo lưu và tải mẫu PR (Save As Template / Load From Template) để nhập liệu nhanh](./images/sap-official/u07-19-creating-a-purchase-requisition--fig3.png)

### 💡 Ví dụ cụ thể (Bài 7.2)
> **Tình huống tại Công ty Việt Tech:** Tháng 12/2026, xưởng lắp ráp cần thêm **300 cục Pin `RM-PIN-48V`**.
> 1. Nhân viên kế hoạch mở **`ME51N`** (*Create Purchase Requisition*):
>    - Tick ô **`Source Determination`** ở góc trên màn hình!
>    - Nhập Item 10: Material = `RM-PIN-48V`, Quantity = `300 PC`, Plant = `1010`, Delivery Date = `20/12/2026`.
> 2. Nhấn `Enter` → Chuyển sang tab **Source of Supply** ở phần Item Details:
>    - SAP **tự động phát hiện Contract `4600000050`** (còn hiệu lực đến 31/12/2026, giá `1.800.000 VNĐ`) và đề xuất chọn làm nguồn cung!
>    - Nếu có nhiều nguồn (VD cả Contract và PIR của NCC khác), SAP hiện danh sách để chọn 1 nguồn (bấm *Assign Source of Supply*).
> 3. Bấm **Save** → sinh **PR `10000255`** đã gán sẵn **Outline Agreement `4600000050`**.

---

## Bài 7.3: Using Advanced Transaction for Purchase Order Creation (`ME21N`)

### 1. Sức mạnh của màn hình `ME21N` (*Create Purchase Order - Advanced*)
Khác với Fiori app cơ bản ở Unit 3, màn hình `ME21N` (SAP Enjoy Transaction) cho phép xử lý cực nhanh nhờ tính năng **Document Overview**:
- Bấm nút **Document Overview On** (cột trái) → chọn **My Purchase Requisitions** (hoặc lọc theo PR/Contract).
- **Kéo thả (Drag & Drop)** hoặc chọn PR rồi bấm nút **Adopt (Biểu tượng giỏ hàng 🛒)** → toàn bộ thông tin NCC, Contract, Vật tư, Số lượng, Đơn giá `1.800.000 VNĐ` chảy tự động sang PO không cần gõ lại 1 chữ!

### 🖼️ Hình minh họa gốc từ SAP Learning (Bài 7.3 — ME21N Document Overview)

**Hình 20.1:** *Cách tạo PO tham chiếu PR trên ME21N bằng nút Adopt hoặc kéo thả vào biểu tượng giỏ hàng*  
![Cách tạo PO tham chiếu PR trên ME21N bằng nút Adopt hoặc kéo thả vào biểu tượng giỏ hàng](./images/sap-official/u07-20-using-advanced-transaction-for-p-fig1.png)

**Hình 20.2:** *Cấu trúc màn hình Document Overview trong ME21N*  
![Cấu trúc màn hình Document Overview trong ME21N](./images/sap-official/u07-20-using-advanced-transaction-for-p-fig2.png)

### 💡 Ví dụ cụ thể (Bài 7.3)
> **Chuyển PR `10000255` thành Contract Release Order (PO):**
> 1. Chị Lan mở **`ME21N`**, bấm **Document Overview On** → bấm icon kính lúp chọn *Purchase Requisitions* → tìm PR `10000255`.
> 2. Chọn PR `10000255` rồi bấm **Adopt** → SAP tự động điền Supplier `100001`, Material `RM-PIN-48V`, Qty `300 PC`, giá **`1.800.000 VNĐ`** (tổng **`540.000.000 VNĐ`**), và tự điền cột *Outline Agreement* = `4600000050 / Item 10`.
> 3. Bấm **Check** (không lỗi) → **Save** → sinh **PO `4500000400`**.
> 4. Quay lại xem Contract `4600000050` (`ME33K` → tab *Release Documentation*): hệ thống đã tự ghi nhận **Released Qty = `300 PC`**, số lượng còn lại của hợp đồng là **`4.700 PC`**!

---

## Bài 7.4: Using Advanced Transaction for Goods Receipt (`MIGO`)

### 1. `MIGO` — "Con dao Thụy Sĩ" của Quản lý Kho (Inventory Management)
Trong SAP S/4HANA, **`MIGO`** (*Post Goods Movement*) thay thế hàng loạt T-Code kho cũ (`MB01`, `MB1A`, `MB1B`, `MB1C` đã bị khai tử trong S/4HANA!). Chỉ trong 1 màn hình `MIGO`, bạn chỉ cần chọn cặp **[Action + Reference Document]** phù hợp:

| Nghiệp vụ kho | Action (Hành động) | Reference (Chứng từ gốc) | Movement Type |
| :--- | :--- | :--- | :---: |
| **Nhập kho mua hàng** | `A01 Goods Receipt` | `R01 Purchase Order` | **`101`** |
| **Hủy chứng từ nhập kho sai** | `A03 Cancellation` | `R02 Material Document` | **`102`** |
| **Trả hàng lỗi lại cho NCC** | `A02 Return Delivery` | `R02 Material Document` | **`122`** |
| **Chuyển kho nội bộ (giữa 2 SLoc)** | `A08 Transfer Posting` | `R10 Other` | **`311`** |
| **Xuất kho cho Cost Center** | `A07 Goods Issue` | `R10 Other` | **`201`** |

### 🖼️ Hình minh họa gốc từ SAP Learning (Bài 7.4 — MIGO & MMBE)

**Hình 21.1:** *Cấu trúc màn hình đơn MIGO: Action, Reference, Movement Type và Find Document*  
![Cấu trúc màn hình đơn MIGO: Action, Reference, Movement Type và Find Document](./images/sap-official/u07-21-using-the-advanced-transaction-f-fig1.png)

**Hình 21.2:** *Sơ đồ phân tích tồn kho theo từng cấp trên giao dịch MMBE (Stock Overview)*  
![Sơ đồ phân tích tồn kho theo từng cấp trên giao dịch MMBE (Stock Overview)](./images/sap-official/u07-21-using-the-advanced-transaction-f-fig2.png)

### 💡 Ví dụ cụ thể (Bài 7.4 — Tình huống nhập kho & trả hàng lỗi)
> **Tiếp nối PO `4500000400` (300 cục Pin × 1.800.000 VNĐ):**
> 1. Ngày 20/12, Minh Phát giao đủ **300 cục** → Thủ kho vào **`MIGO`**: chọn `A01 Goods Receipt` + `R01 Purchase Order` = `4500000400`, MvT **`101`**, SLoc `101A`, tick *Item OK* → **Post** → sinh Material Doc **`5000000510`** (Kho tăng `+300`, Nợ Kho `540tr` / Có GR/IR `540tr`).
> 2. Hôm sau bộ phận QC kiểm tra phát hiện **10 cục pin bị móp vỏ** phải trả lại Minh Phát:
>    - Thủ kho vào **`MIGO`**: chọn `A02 Return Delivery` + `R02 Material Document` = `5000000510`, MvT **`122`**, sửa số lượng trả = **`10 PC`**, nhập Reason for Movement = `0002 (Damaged)` → **Post**!
>    - **Kết quả:** Tồn kho giảm `-10` (còn 290 cục), bút toán đảo tự động **Nợ GR/IR `18tr` / Có Kho `18tr`**, và PO `4500000400` tự mở lại 10 cục để NCC giao bù!

---

## Bài 7.5: Using Advanced Transaction for Invoice Verification (`MIRO`)

### 1. Các chức năng nâng cao trên `MIRO`
Ngoài nhập hóa đơn thông thường (*1 - Invoice*), **`MIRO`** xử lý toàn bộ các nghiệp vụ phức tạp trong thực tế kế toán:
- **4 loại giao dịch (Transaction Dropdown góc trên trái):**
  1. **Invoice:** Hóa đơn thông thường (phát sinh phải trả NCC).
  2. **Credit Memo:** Hóa đơn điều chỉnh giảm / hàng trả lại (giảm công nợ phải trả NCC).
  3. **Subsequent Debit:** Nợ bổ sung — NCC thu thêm tiền cho số lượng đã xuất hóa đơn trước đó (tăng giá trị, **không** tăng số lượng).
  4. **Subsequent Credit:** Có bổ sung — NCC chiết khấu/giảm giá sau khi đã xuất hóa đơn (giảm giá trị, **không** giảm số lượng).
- **Planned vs Unplanned Delivery Costs:** Xử lý chi phí vận chuyển/bảo hiểm đã dự kiến trên PO hoặc phát sinh đột xuất (tab *Details* → ô *Unpl. Del. Csts*).
- **Park (`MIR7`) vs Hold:** Lưu nháp (*Hold*) chưa sinh số chứng từ FI, hoặc *Park* (đã cấp số chứng từ để cấp trên kiểm tra duyệt sau).
- **Simulate:** Nút **cực kỳ quan trọng** giúp xem trước toàn bộ định khoản Nợ/Có trước khi bấm Post!

### 🖼️ Hình minh họa gốc từ SAP Learning (Bài 7.5 — MIRO)

**Hình 22.1:** *Hướng dẫn 7 bước nhập Hóa đơn tham chiếu PO ngay trên màn hình MIRO (kèm đèn xanh Balance = 0)*  
![Hướng dẫn 7 bước nhập Hóa đơn tham chiếu PO ngay trên màn hình MIRO (kèm đèn xanh Balance = 0)](./images/sap-official/u07-22-using-the-advanced-transaction-f-fig1.png)

### 💡 Ví dụ cụ thể (Bài 7.5 — Nhập Hóa đơn có Chi phí Vận chuyển phát sinh)
> **Tiếp nối PO `4500000400` (thực nhận ròng sau khi trả 10 cục lỗi = `290 cục × 1.800.000 = 522.000.000 VNĐ`):**  
> Minh Phát xuất Hóa đơn gồm tiền hàng `522.000.000 VNĐ` + phí xe tải tăng ca ngoài dự kiến (**Unplanned Delivery Cost**) `3.000.000 VNĐ` + VAT 10% (`52.500.000 VNĐ`) = Tổng thanh toán **`577.500.000 VNĐ`**.
> 1. Kế toán mở **`MIRO`**, chọn Transaction = **`1 - Invoice`**:
>    - Amount = `577.500.000 VNĐ`, tick *Calculate Tax* (`V1` - 10%).
>    - Tham chiếu PO `4500000400` → SAP tự kéo đúng số lượng thực nhận ròng **`290 PC` = `522.000.000 VNĐ`** *(tự trừ 10 cục đã Return Delivery MvT 122!)*.
>    - Chuyển sang tab **Details**, nhập **Unpl. Del. Csts = `3.000.000 VNĐ`**.
> 2. Balance về **`0` (🟢)** → Bấm **Simulate** kiểm tra bút toán:
>    - **Nợ GR/IR (`WRX`):** `522.000.000`
>    - **Nợ Tồn kho (`BSX`)** *(phân bổ phí vận chuyển vào giá vốn hàng tồn)*: `3.000.000`
>    - **Nợ Thuế VAT (`VST`):** `52.500.000`
>    - **Có Phải trả Minh Phát (`BP 100001`):** `577.500.000`
> 3. Khớp tuyệt đối → Bấm **Post**!

---

## 📝 Tóm tắt Ôn nhanh Unit 07
- **Contract (`ME31K`):** `MK` (theo Số lượng), `WK` (theo Giá trị); **không có lịch giao hàng**, phải tạo PO (*Release Order*) để gọi hàng.
- **Thứ tự Source Determination:** Quota Arrangement → Source List → Outline Agreement (Contract/SA) → Info Record.
- **Bộ 3 nâng cao:** `ME21N` (Document Overview + Adopt), `MIGO` (101 nhập, 102 hủy, 122 trả NCC), `MIRO` (Invoice / Credit Memo / Sub. Debit / Sub. Credit / Unplanned Delivery Cost / Simulate).

## ✅ Câu hỏi tự kiểm tra (Self-Check Quiz)
1. Sự khác biệt cốt lõi giữa **Quantity Contract (`MK`)** và **Value Contract (`WK`)** là gì?
2. Khi đã nhập kho `MIGO` (`101`) nhưng phát hiện hàng hư hỏng cần trả lại NCC, bạn dùng Movement Type nào?
3. NCC gửi hóa đơn tính thêm phí phụ trội (giá tăng thêm nhưng số lượng không đổi) cho lô hàng đã xuất hóa đơn trước đó. Trên `MIRO` chọn loại giao dịch nào?

<details>
<summary>👉 Bấm để xem đáp án</summary>

1. **`MK`** quản lý theo **tổng số lượng cam kết (Target Quantity)**, còn **`WK`** quản lý theo **tổng giá trị tiền cam kết (Target Value)**.
2. Movement Type **`122`** (*Return Delivery to Vendor*).
3. **`Subsequent Debit`** (Nợ bổ sung).
</details>
