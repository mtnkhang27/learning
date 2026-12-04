# Unit 05: Stock Material Compared with Consumable Material
*(So sánh Mua Hàng Lưu Kho vs Mua Hàng Tiêu Dùng Trực Tiếp)*

> **Thuộc khóa học:** SAP S4500 — *Business Processes in SAP S/4HANA Sourcing and Procurement*  
> **Mục tiêu bài học:** Phân biệt rõ ràng khi nào mua hàng vào kho (**Stock Material**) và khi nào mua ghi thẳng chi phí (**Consumable Material**), nắm vững **Account Assignment Category**, sự khác nhau giữa **Valuated GR** và **Non-Valuated GR**, cũng như cách hạch toán kế toán của cả hai.

![So sánh Mua Hàng Lưu Kho vs Mua Tiêu Dùng Trực Tiếp](./images/05-stock-vs-consumable.png)

---

## Bài 5.1: Comparing Procurement of Stock vs. Consumable Materials

Trong doanh nghiệp không phải thứ gì mua về cũng cất vào kho quản lý tồn kho! Hãy phân biệt hai loại hình mua sắm cơ bản nhất trong SAP MM:

| Tiêu chí so sánh | Stock Material *(Hàng lưu kho)* | Consumable Material *(Hàng tiêu dùng trực tiếp)* |
| :--- | :--- | :--- |
| **Mục đích sử dụng** | Nhập kho để sản xuất hoặc bán lại; quản lý cả **Số lượng** và **Giá trị** tồn kho | Dùng ngay cho phòng ban, dự án hoặc ghi nhận tài sản; **KHÔNG** tăng tồn kho |
| **Material Master** | **Bắt buộc phải có** (có Accounting View) | **Không bắt buộc!** Có thể gõ mô tả tay (*Short Text*) + *Material Group*, hoặc dùng Material Type `NLAG` (Non-stock) / `UNBW` (Non-valuated) |
| **Account Assignment Category trên PO** | **Để trống (Blank)** | **Bắt buộc nhập!** VD: `K` (Cost Center), `A` (Asset), `P` (Project), `F` (Order) |
| **Storage Location trên PO** | Cần có (để biết nhập vào kho nào) | **Không cần** (vì giao thẳng cho người/phòng sử dụng) |
| **Xác định TK Kế toán (G/L)** | Tự động 100% qua **Valuation Class** của Material Master → TK Tồn kho (`BSX`) | Tự gợi ý qua **Material Group** (hoặc nhập tay) → TK Chi phí P&L (`KBS`/`GBB`) |
| **Goods Receipt (GR)** | Luôn là **Valuated GR** (phát sinh bút toán lúc GR) | Có thể chọn **Valuated GR** *(mặc định)* hoặc **Non-Valuated GR** *(chỉ hạch toán chi phí lúc nhập Hóa đơn MIRO!)* |

---

## Bài 5.2: Account Assignment Category & Single / Multiple Account Assignment

Khi mua **Consumable Material**, vì hàng không vào kho (Tài sản) mà tính thẳng vào Chi phí (hoặc Tài sản cố định), SAP bắt buộc phải biết **"Ai là người chịu khoản chi phí này?"** → Đó chính là **Account Assignment Category**:

- **`K` — Cost Center:** Phòng ban chịu chi phí (VD: Phòng Marketing, Phòng IT, Phòng Nhân sự).
- **`A` — Asset:** Mua Tài sản cố định (VD: Máy ép khung xe, Xe nâng hàng — cần nhập mã Asset).
- **`P` — Project (WBS Element):** Tính chi phí trực tiếp vào một dự án (tích hợp phân hệ PS).
- **`F` — Order (Internal Order):** Tính vào một lệnh nội bộ (VD: Sự kiện ra mắt xe mới).
- **`U` — Unknown:** Chỉ dùng được trên **Purchase Requisition (PR)** khi người yêu cầu chưa biết hạch toán vào đâu — nhưng khi chuyển sang **PO** bắt buộc phải đổi sang `K`, `A`, `P`...

> **Mở rộng — Multiple Account Assignment (Chia chi phí cho nhiều đối tượng):**  
> Trên 1 dòng PO, bạn hoàn toàn có thể chia chi phí theo **Số lượng (Quantity)** hoặc **Phần trăm (%)** cho nhiều phòng ban cùng chịu! *(Lưu ý: Nếu dùng Multiple Account Assignment cho Consumable, ta thường dùng Valuated GR hoặc Non-Valuated GR tùy cấu hình phân bổ).*

---

### 🖼️ Sơ đồ gốc từ SAP Learning (Unit 05 — Account Assignment, PR & Chuyển PR thành PO)

**Hình 12.1:** *Sơ đồ phân bổ chi phí cho nhiều Cost Center trên cùng một dòng PO (Multiple Account Assignment)*  
![Sơ đồ phân bổ chi phí cho nhiều Cost Center trên cùng một dòng PO (Multiple Account Assignment)](./images/sap-official/u05-12-comparing-procurement-processes--fig1.png)

**Hình 13.1:** *Purchase Requisition (thủ công hoặc MRP) có thể chuyển thành RFQ, PO hoặc Outline Agreement*  
![Purchase Requisition (thủ công hoặc MRP) có thể chuyển thành RFQ, PO hoặc Outline Agreement](./images/sap-official/u05-13-creating-a-purchase-requisition-fig1.png)

**Hình 13.2:** *Danh sách Purchase Requisition và cách tạo PO tham chiếu PR*  
![Danh sách Purchase Requisition và cách tạo PO tham chiếu PR](./images/sap-official/u05-13-creating-a-purchase-requisition-fig2.png)

**Hình 14.1:** *Mục tiêu & luồng chuyển đổi từ Purchase Requisition sang Purchase Order*  
![Mục tiêu & luồng chuyển đổi từ Purchase Requisition sang Purchase Order](./images/sap-official/u05-14-creating-a-purchase-order-with-r-fig1.png)

## 💡 Ví dụ cụ thể (Bài 5.1 & 5.2 — 2 Đơn hàng cùng ngày tại Việt Tech)

### Ví dụ 1: Mua Hàng Lưu Kho (Stock Material)
- **Tình huống:** Việt Tech mua **50 cái Yên xe (`RM-YEN-01`)** giá `200.000 VNĐ/cái` = **`10.000.000 VNĐ`** để nhập kho lắp ráp.
- **Cách nhập PO (`ME21N`):**
  - Account Assignment (`A`): **Để trống**
  - Material: `RM-YEN-01` | Qty: `50 PC` | Plant: `1010` | SLoc: `101A`
- **Bút toán khi GR (`MIGO`):**
  - **Nợ (Dr) TK Tồn kho Nguyên liệu (`152100` — BSX):** `10.000.000` *(Lên Bảng Cân đối Kế toán)*
  - **Có (Cr) TK GR/IR (`331999` — WRX):** `10.000.000`
- **Tồn kho `RM-YEN-01`:** Tăng **+50 cái**.

### Ví dụ 2: Mua Hàng Tiêu Dùng Trực Tiếp (Consumable Material — KHÔNG cần Material Master)
- **Tình huống:** Phòng Hành chính (`Cost Center CC-ADMIN`) và Phòng Marketing (`Cost Center CC-MKT`) cùng mua chung **100 thùng giấy in A4** tổng tiền **`10.000.000 VNĐ`** (chưa VAT) từ Công ty Thiên Long (`BP 100002`), chia tỷ lệ **60% cho Hành chính / 40% cho Marketing**. Giấy mua về dùng ngay, không nhập kho vật tư.
- **Cách nhập PO (`ME21N`):**
  - Account Assignment (`A`): **`K`** (Cost Center)
  - Material: **Để trống!** → Gõ Short Text: *"Giấy in A4 Double A 80gsm"*
  - Material Group: `VPP01` (Văn phòng phẩm) | Qty: `100 THÙNG` | Net Price: `100.000 VNĐ` | Plant: `1010` | SLoc: **Để trống**
  - Tab **Account Assignment** (bật Multiple Account Assignment theo `%`):
    - Dòng 1: `60%` → G/L Account `642300` (Chi phí VPP) → Cost Center **`CC-ADMIN`**
    - Dòng 2: `40%` → G/L Account `641300` (Chi phí VPP) → Cost Center **`CC-MKT`**
- **Bút toán khi Valuated GR (`MIGO`):**
  - **Nợ (Dr) TK Chi phí VPP (`642300`) — `CC-ADMIN`:** `6.000.000` *(Lên Báo cáo KQKD — P&L)*
  - **Nợ (Dr) TK Chi phí VPP (`641300`) — `CC-MKT`:** `4.000.000`
  - **Có (Cr) TK GR/IR (`331999` — WRX):** `10.000.000`
- **Bút toán khi Hóa đơn về (`MIRO` — VAT 10% = 1tr):**
  - **Nợ (Dr) TK GR/IR (`331999`):** `10.000.000`
  - **Nợ (Dr) TK Thuế VAT (`133100`):** `1.000.000`
  - **Có (Cr) Phải trả Thiên Long (`BP 100002`):** `11.000.000`

### Ví dụ 3: So sánh nếu chọn **Non-Valuated GR** cho Ví dụ 2
- Nếu trên tab *Delivery* của PO, chị Lan bỏ tick `GR Non-Valuated`? Không — ngược lại, nếu chị **TICK vào ô `GR Non-Valuated`**:
  - **Lúc nhập kho (`MIGO`):** Chỉ sinh Material Document xác nhận số lượng 100 thùng đã nhận, **KHÔNG sinh bất kỳ bút toán kế toán FI nào** (không qua GR/IR!).
  - **Lúc nhập Hóa đơn (`MIRO`):** Lúc này mới ghi nhận thẳng Chi phí:
    - **Nợ TK Chi phí VPP `CC-ADMIN`:** `6.000.000`
    - **Nợ TK Chi phí VPP `CC-MKT`:** `4.000.000`
    - **Nợ TK Thuế VAT:** `1.000.000`
    - **Có Phải trả Thiên Long:** `11.000.000`

---

## 📝 Tóm tắt Ôn nhanh Unit 05
- **Stock Material:** Bắt buộc có Material Master + **không** nhập Account Assignment + tăng tồn kho (Tài sản Balance Sheet).
- **Consumable Material:** Không bắt buộc có Material Master + **bắt buộc** nhập Account Assignment (`K`, `A`, `P`, `F`) + ghi thẳng Chi phí (P&L) hoặc Tài sản cố định.
- **Non-Valuated GR** chỉ dùng được cho Consumable (có Account Assignment), không có bút toán lúc GR — toàn bộ chi phí hạch toán ở bước `MIRO`.

## ✅ Câu hỏi tự kiểm tra (Self-Check Quiz)
1. Có thể tạo Purchase Order mua hàng mà **không nhập Material Number** trong SAP S/4HANA được không? Nếu có thì bắt buộc phải nhập những trường nào?
2. Khi mua Consumable Material có tick **`GR Non-Valuated`**, tài khoản `GR/IR (WRX)` có được sử dụng không?
3. Account Assignment Category `U` (Unknown) có dùng được trên Purchase Order không?

<details>
<summary>👉 Bấm để xem đáp án</summary>

1. **Có!** Khi mua **Consumable Material**, bạn có thể để trống Material Number nhưng **bắt buộc nhập**: *Account Assignment Category*, *Short Text*, *Material Group*, *Quantity*, *Order Unit*, *Price*, *Plant* (và đối tượng chịu chi phí như Cost Center + G/L Account).
2. **Không!** Vì lúc GR không phát sinh bút toán FI, nên lúc `MIRO` sẽ hạch toán thẳng Nợ TK Chi phí / Có Phải trả NCC mà bỏ qua `GR/IR`.
3. **Không!** `U` chỉ được phép dùng trên Purchase Requisition (PR); khi chuyển sang PO phải chỉ định rõ đối tượng cụ thể (`K`, `A`, `P`, `F`...).
</details>
