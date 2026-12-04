# Unit 03: Plain Procurement Process
*(Quy trình Mua hàng Cơ bản: PO → Goods Receipt → Invoice Verification)*

> **Thuộc khóa học:** SAP S4500 — *Business Processes in SAP S/4HANA Sourcing and Procurement*  
> **Mục tiêu bài học:** Thực hành thuần thục 3 bước giao dịch xương sống của SAP MM (**Tạo PO → Nhập kho GR → Nhập Hóa đơn MIRO**), hiểu cấu trúc màn hình chứng từ, cơ chế **3-Way Match** và bút toán kế toán tự động đi kèm.

![Quy trình Mua hàng Cơ bản, Đối chiếu 3 bên & Bút toán FI](./images/03-plain-procurement-3way-match.png)

---

## Bài 3.1: Creating a Purchase Order (Tạo Đơn mua hàng — PO)

### 1. Bản chất của Purchase Order (PO)
**Purchase Order (PO)** là chứng từ thương mại mang tính cam kết pháp lý giữa doanh nghiệp và Nhà cung cấp, chốt rõ: *Mua cái gì? Bao nhiêu? Giá bao nhiêu? Giao ở đâu, ngày nào? Điều kiện thanh toán ra sao?*

- **Fiori App:** *Manage Purchase Orders* (hoặc *Create Purchase Order - Advanced* = `ME21N`).
- **Cấu trúc 3 phần chuẩn của một PO:**
  1. **Header (Đầu đơn hàng):** Thông tin chung cho toàn PO — Nhà cung cấp (Supplier), Purchasing Org, Purchasing Group, Company Code, Đồng tiền, Điều kiện thanh toán (Payment Terms).
  2. **Item Overview (Danh sách dòng hàng):** Các mặt hàng đặt mua — Mã vật tư (Material), Số lượng (PO Quantity), Đơn giá (Net Price), Ngày giao hàng (Delivery Date), Plant, Storage Location.
  3. **Item Details (Chi tiết từng dòng hàng):** Các tab chuyên sâu cho dòng đang chọn — *Delivery*, *Invoice* (chứa mã thuế Tax Code, ô tick `GR-Based IV`), *Conditions* (cơ cấu giá/chiết khấu/phí ship), và đặc biệt là tab **`Purchase Order History`** (xuất hiện sau khi có GR/IR để theo dõi toàn bộ lịch sử giao nhận).
- **Tác động Kế toán:** ❌ **KHÔNG** tạo bút toán kế toán vào Sổ cái (G/L).

### 🖼️ Sơ đồ gốc từ SAP Learning (Bài 3.1 — Purchase Order)

**Hình 5.1:** *Quy trình xử lý Đơn mua hàng (Purchase Order) tới Nhà cung cấp hoặc Plant khác*  
![Quy trình xử lý Đơn mua hàng (Purchase Order) tới Nhà cung cấp hoặc Plant khác](./images/sap-official/u03-05-creating-a-purchase-order-fig1.png)

**Hình 5.2:** *Các kênh xuất bản & gửi PO cho NCC (Máy in, Email, XML/EDI)*  
![Các kênh xuất bản & gửi PO cho NCC (Máy in, Email, XML/EDI)](./images/sap-official/u03-05-creating-a-purchase-order-fig2.png)

### 💡 Ví dụ cụ thể (Bài 3.1)
> **Tình huống tại Công ty Việt Tech:** Chị Lan tạo đơn mua **100 cái Lốp xe 20 inch (`RM-BANH-20`)** từ **Công ty Minh Phát (`BP 100001`)**.
> - Mở app *Manage Purchase Orders* → bấm **Create**:
>   - **Header:** Supplier = `100001`, Purchasing Org = `1010`, Purchasing Group = `001`, Company Code = `1010`, Currency = `VND`.
>   - **Item 10:** Material = `RM-BANH-20`, Quantity = `100 PC`, Net Price = `100.000 VND`, Plant = `1010`, Storage Location = `101A`, Delivery Date = `10/12/2026`.
>   - **Tab Invoice:** Tax Code = `V1` (VAT đầu vào 10%), tick `GR-Based IV`.
> - Bấm **Order (Save)** → SAP cấp số **PO `4500000201`**, tổng giá trị trước thuế **10.000.000 VNĐ**. Chưa có bút toán FI nào sinh ra.

---

## Bài 3.2: Posting a Goods Receipt (Nhập kho Hàng mua — GR)

### 1. Điều gì xảy ra trong hệ thống khi Post Goods Receipt?
Khi hàng thực tế về đến cổng kho, thủ kho nhập kho **tham chiếu số PO** (Movement Type chuẩn: **`101`** — *Goods Receipt for Purchase Order into Warehouse*).

- **Fiori App:** *Post Goods Receipt for Purchasing Document* (hoặc *Post Goods Movement* = `MIGO`).
- **5 kết quả tự động xảy ra ngay khi bấm Post:**
  1. Tạo **Material Document** (chứng từ kho ghi nhận tăng số lượng tồn kho tại `Plant 1010 / SLoc 101A`).
  2. Tạo **Accounting Document** (chứng từ kế toán tăng giá trị tài sản tồn kho trên Sổ cái).
  3. Cập nhật tab **`Purchase Order History`** trên PO (Buyer nhìn vào biết ngay đã giao bao nhiêu, còn thiếu bao nhiêu).
  4. Tính lại giá bình quân gia quyền (nếu vật tư dùng Price Control `V`).
  5. Cho phép in phiếu nhập kho (**GR Slip**) và gửi thông báo tới Buyer nếu cấu hình.

### 🖼️ Sơ đồ gốc từ SAP Learning (Bài 3.2 — Goods Receipt)

**Hình 6.1:** *Vị trí của Goods Receipt (Bước 2) trong quy trình mua hàng cơ bản*  
![Vị trí của Goods Receipt (Bước 2) trong quy trình mua hàng cơ bản](./images/sap-official/u03-06-posting-a-goods-receipt-fig1.png)

**Hình 6.2:** *Các bước và chứng từ sinh ra khi Nhập kho theo PO (Material Doc + Accounting Doc)*  
![Các bước và chứng từ sinh ra khi Nhập kho theo PO (Material Doc + Accounting Doc)](./images/sap-official/u03-06-posting-a-goods-receipt-fig2.png)

**Hình 6.3:** *Movement Types phổ biến: Nhập kho (101) và Trả hàng lại cho NCC (122)*  
![Movement Types phổ biến: Nhập kho (101) và Trả hàng lại cho NCC (122)](./images/sap-official/u03-06-posting-a-goods-receipt-fig3.png)

### 💡 Ví dụ cụ thể (Bài 3.2)
> **Tiếp nối PO `4500000201` (100 cái Lốp xe × 100.000 VNĐ = 10.000.000 VNĐ):**  
> Sáng 10/12, xe giao đủ **100 cái** lốp xe kèm Phiếu giao hàng số `DN-8899`.
> 1. Thủ kho mở *Post Goods Receipt for Purchasing Document* (hoặc `MIGO` → chọn `A01 Goods Receipt` + `R01 Purchase Order`).
> 2. Nhập số PO `4500000201` → hệ thống tự kéo ra dòng 10 (`RM-BANH-20`, SL 100, SLoc `101A`).
> 3. Gõ Delivery Note `DN-8899`, tick **Item OK**, bấm **Post**.
> 4. **Kết quả sinh ra:**
>    - **Material Document:** `5000000310` → Tồn kho `RM-BANH-20` tại `101A` tăng **+100 cái**.
>    - **Accounting Document:** `5000000088` với bút toán tự động:
>      - **Nợ (Dr) TK Hàng tồn kho (`BSX` — 152100):** `10.000.000 VNĐ`
>      - **Có (Cr) TK Trung gian GR/IR (`WRX` — 331999):** `10.000.000 VNĐ`

---

## Bài 3.3: Entering an Invoice (Kiểm tra & Nhập Hóa đơn — Logistics Invoice Verification)

### 1. Logistics Invoice Verification (LIV) & Cơ chế 3-Way Match
Bước này là cầu nối cuối cùng của phân hệ MM sang FI-AP. Khi NCC gửi hóa đơn, kế toán mua hàng nhập hóa đơn **tham chiếu số PO hoặc số Delivery Note**.

- **Fiori App:** *Create Supplier Invoice* (hoặc *Create Supplier Invoice - Advanced* = `MIRO`).
- **Cơ chế đối chiếu 3 bên (Three-Way Match):**
  - Hệ thống lấy **Đơn giá trên PO** + **Số lượng thực nhập trên GR** để tính ra số tiền đề xuất.
  - So sánh với **Số tiền & Số lượng ghi trên Hóa đơn NCC**.
  - Kiểm tra đèn **Balance**: Phải bằng **`0`** (Đèn Xanh 🟢) mới được bấm **Post**.
  - Nếu có chênh lệch giá hoặc số lượng vượt ngưỡng cho phép (**Tolerance Limits**): Hóa đơn vẫn có thể Post nhưng hệ thống tự động gắn **Payment Block (Chặn thanh toán)** để cấp trên kiểm tra và gỡ chặn qua `MRBR` (*Release Blocked Invoices*).

### 🖼️ Sơ đồ gốc từ SAP Learning (Bài 3.3 — Invoice Verification)

**Hình 7.1:** *Vị trí của Invoice Receipt (Bước 3) trong quy trình mua hàng cơ bản*  
![Vị trí của Invoice Receipt (Bước 3) trong quy trình mua hàng cơ bản](./images/sap-official/u03-07-entering-an-invoice-fig1.png)

**Hình 7.2:** *Sơ đồ quy trình Kiểm tra Hóa đơn (PO + GR + Hóa đơn NCC → Invoice Doc + Accounting Doc)*  
![Sơ đồ quy trình Kiểm tra Hóa đơn (PO + GR + Hóa đơn NCC → Invoice Doc + Accounting Doc)](./images/sap-official/u03-07-entering-an-invoice-fig2.png)

**Hình 7.3:** *Tổng quan các trường dữ liệu cốt lõi trên một Hóa đơn Nhà cung cấp (Supplier Invoice)*  
![Tổng quan các trường dữ liệu cốt lõi trên một Hóa đơn Nhà cung cấp (Supplier Invoice)](./images/sap-official/u03-07-entering-an-invoice-fig3.png)

### 💡 Ví dụ cụ thể (Bài 3.3)
> **Tiếp nối PO `4500000201` và GR `5000000310`:**  
> Ngày 11/12, Công ty Minh Phát gửi Hóa đơn VAT số `HD-000456` với tổng tiền thanh toán **11.000.000 VNĐ** (tiền hàng 10.000.000 + thuế VAT 10% là 1.000.000).
> 1. Kế toán mở *Create Supplier Invoice* (`MIRO`):
>    - **Invoice Date:** `11/12/2026` | **Reference:** `HD-000456`
>    - **Gross Invoice Amount:** `11.000.000 VNĐ`
>    - Tick **Calculate Tax** (để hệ thống tự tính 10% VAT dựa trên mã thuế `V1`).
> 2. Ở phần *Purchasing Document References*, gõ PO `4500000201` → hệ thống tự kéo dòng 100 cái × 100.000 = `10.000.000 VNĐ` + VAT `1.000.000 VNĐ`.
> 3. Ô **Balance = `0,00 VNĐ` (🟢 Đèn xanh)** → Bấm **Simulate** kiểm tra trước bút toán → Bấm **Post**!
> 4. **Kết quả sinh ra:**
>    - **MM Invoice Document:** `5105600120` (đồng thời cập nhật lên tab *PO History* của PO `4500000201`).
>    - **FI Accounting Document:** `5100000045` với bút toán tự động:
>      - **Nợ (Dr) TK Trung gian GR/IR (`WRX` — 331999):** `10.000.000 VNĐ` *(Triệt tiêu số dư GR/IR ở bước GR về 0!)*
>      - **Nợ (Dr) TK Thuế GTGT đầu vào (`VST` — 133100):** `1.000.000 VNĐ`
>      - **Có (Cr) TK Phải trả Nhà cung cấp (`BP 100001` — 331100):** `11.000.000 VNĐ`
>
> *(Kịch bản mở rộng nếu sai lệch: Giả sử Minh Phát xuất hóa đơn sai thành 12.100.000 VNĐ — tức đơn giá tăng lên 110k/cái, chênh +10% vượt ngưỡng cho phép 5%. Nếu kế toán vẫn sửa dòng hàng thành 11tr và Post, SAP sẽ báo cảnh báo vàng và tự động **Block thanh toán** hóa đơn này!)*

---

## 📝 Tóm tắt Ôn nhanh Unit 03
- **PO (`ME21N`):** Không có bút toán FI.
- **GR (`MIGO`, MvT `101`):** Sinh Material Doc + FI Doc (**Nợ Kho `BSX` / Có `GR/IR WRX`**).
- **IR (`MIRO`):** Sinh MM Invoice Doc + FI Doc (**Nợ `GR/IR WRX` + Nợ Thuế `VST` / Có Phải trả NCC**).
- **Tại sao dùng TK `GR/IR`?** Để cầu nối khi ngày nhận hàng và ngày nhận hóa đơn khác nhau — khi cả 2 bước hoàn tất, số dư `GR/IR` tự triệt tiêu về `0`.

## ✅ Câu hỏi tự kiểm tra (Self-Check Quiz)
1. Tài khoản trung gian `GR/IR` (Transaction Key `WRX`) được ghi bên **Nợ (Debit)** hay bên **Có (Credit)** tại thời điểm Nhập kho (Goods Receipt)?
2. Khi nhập hóa đơn trên `MIRO`, điều kiện bắt buộc để nút **Post** hoạt động là gì?
3. Làm sao Buyer xem được một PO đã nhập kho bao nhiêu cái và đã xuất hóa đơn bao nhiêu tiền ngay trên màn hình PO?

<details>
<summary>👉 Bấm để xem đáp án</summary>

1. Ghi bên **Có (Credit)** lúc GR (*Nợ Kho / Có GR/IR*), sau đó ghi bên **Nợ (Debit)** lúc MIRO để triệt tiêu về 0.
2. **Balance phải bằng `0`** (chênh lệch giữa tổng tiền nhập ở Header và tổng tiền các dòng hàng + thuế bằng 0, đèn xanh).
3. Xem tại tab **`Purchase Order History`** trong khu vực *Item Details* của PO.
</details>
