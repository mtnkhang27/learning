# Unit 08: Automated Procurement Process
*(Quy trình Mua hàng Tự động hóa Toàn phần: MRP → Auto PO → ERS)*

> **Thuộc khóa học:** SAP S4500 — *Business Processes in SAP S/4HANA Sourcing and Procurement*  
> **Mục tiêu bài học:** Nắm trọn kiến trúc tự động hóa "không chạm" (Touchless Procurement) trong SAP S/4HANA: chạy **MRP Live (`MD01N`)** tự sinh PR, chạy **Auto PO (`ME59N`)** tự phát hành đơn đặt hàng, và chạy **ERS (`MRRL`)** tự quyết toán hóa đơn mà **không cần chờ NCC gửi hóa đơn**!

![Tự động hóa Toàn phần Quy trình Mua hàng: MRP -> Auto PO -> ERS](./images/08-automated-procurement-mrp-ers.png)

---

## Bài 8.1: Running Material Requirements Planning (Chạy Hoạch định Nhu cầu — MRP)

### 1. MRP hoạt động như thế nào?
Thay vì để thủ kho đi kiểm đếm từng kệ hàng rồi viết giấy báo sắp hết hàng, **MRP (Material Requirements Planning)** trong SAP S/4HANA tự động quét tồn kho hiện tại, các đơn hàng đang về và nhu cầu sản xuất để tự động đề xuất mua hàng (**Purchase Requisition**).

- **2 phương pháp MRP phổ biến nhất trong MM:**
  1. **Consumption-Based Planning — Reorder Point (`VB`):** Dựa trên **Điểm đặt hàng lại (Reorder Point)**. Hễ tồn kho tụt xuống **dưới mức Reorder Point**, MRP lập tức tạo PR bổ sung! *(Rất phổ biến cho vật tư tiêu hao đều đặn như ốc vít, bao bì, lốp xe).*
  2. **Deterministic MRP (`PD`):** Dựa trên kế hoạch sản xuất (BOM / Sales Order) tính chính xác từng ngày cần bao nhiêu linh kiện.
- **Công cụ chạy MRP trong S/4HANA:** **`MD01N`** (**MRP Live** — tối ưu tốc độ trên SAP HANA, chạy trực tiếp trong bộ nhớ RAM nhanh gấp nhiều lần `MD01` cũ) hoặc Fiori App ***Schedule MRP Runs*** & ***Monitor Material Coverage***.

### 🖼️ Sơ đồ gốc từ SAP Learning (Bài 8.1 — MRP & Source Determination)

**Hình 23.1:** *Sơ đồ tổng thể quy trình chạy MRP (Hoạch định nhu cầu vật tư)*  
![Sơ đồ tổng thể quy trình chạy MRP (Hoạch định nhu cầu vật tư)](./images/sap-official/u08-23-running-materials-requirements-p-fig1.png)

**Hình 23.2:** *So sánh 3 phương pháp tính cỡ lô (Lot Size): Lot-for-lot, Fixed Lot Size và Replenish up to Max Stock*  
![So sánh 3 phương pháp tính cỡ lô (Lot Size): Lot-for-lot, Fixed Lot Size và Replenish up to Max Stock](./images/sap-official/u08-23-running-materials-requirements-p-fig2.png)

**Hình 23.3:** *Các nhóm dữ liệu MRP quan trọng trong Material Master (MRP, Forecast, Purchasing)*  
![Các nhóm dữ liệu MRP quan trọng trong Material Master (MRP, Forecast, Purchasing)](./images/sap-official/u08-23-running-materials-requirements-p-fig3.png)

**Hình 23.4:** *Màn hình cấu hình MRP Area trong tab MRP 1 của Material Master*  
![Màn hình cấu hình MRP Area trong tab MRP 1 của Material Master](./images/sap-official/u08-23-running-materials-requirements-p-fig4.png)

**Hình 23.5:** *Luồng tự động xác định Nguồn cung (Source Determination) khi chạy MRP*  
![Luồng tự động xác định Nguồn cung (Source Determination) khi chạy MRP](./images/sap-official/u08-23-running-materials-requirements-p-fig5.png)

### 💡 Ví dụ cụ thể (Bài 8.1)
> **Tình huống tại Công ty Việt Tech:** Mã vật tư **Ốc vít inox M8 (`RM-OCVIT-M8`)** dùng rất đều mỗi ngày, không thể để đứt hàng nhưng cũng không muốn nhân viên phải canh kho mỗi ngày.
> - **Cài đặt trên Material Master (`MM02` — Tab MRP 1):**
>   - `MRP Type` = **`VB`** *(Manual Reorder Point Planning)*
>   - `Reorder Point` = **`1.000 cái`**
>   - `Lot Sizing Procedure` = **`FX`** *(Fixed Lot Size)* = **`5.000 cái`** *(mỗi lần đặt luôn đặt tròn 5.000 cái)*
> - **Diễn biến thực tế:**
>   - Sáng 01/12, tồn kho `RM-OCVIT-M8` đang là `1.200 cái`. Xưởng xuất dùng `400 cái` → Tồn kho tụt xuống còn **`800 cái`** (< Reorder Point `1.000`)!
>   - 22:00 tối, hệ thống tự chạy Background Job **MRP Live (`MD01N`)**.
>   - MRP phát hiện `800 < 1.000` → **Tự động tạo PR số `10000901`** yêu cầu mua **`5.000 cái`** `RM-OCVIT-M8`!
>   - Nhờ trong **Source List (`ME01`)** đã khai báo NCC *Kim Khí Hùng Cường (`BP 100005`)* kèm cột **MRP = `1`** (*Record relevant to MRP*), MRP **tự động gán luôn NCC `100005` + Purchasing Info Record (giá 500 VNĐ/cái)** vào PR `10000901`!

---

## Bài 8.2: Automating Purchase Order Creation (Tự động Tạo Đơn mua hàng — `ME59N`)

### 1. Cơ chế & 4 Điều kiện BẮT BUỘC để chạy Auto PO
Thay vì Buyer phải mở từng PR lên chuyển thành PO, SAP cho phép chạy **`ME59N`** (*Automatic Generation of Purchase Orders* / Fiori App: ***Schedule Purchasing Document Creation***) theo lịch định kỳ (VD: 1 tiếng chạy 1 lần) để gom tất cả PR đủ điều kiện và tự động tạo PO!

> **🔑 4 ĐIỀU KIỆN BẮT BUỘC (CỰC HAY RA THI CHỨNG CHỈ!):**
> 1. **Material Master** (Purchasing View): Phải tick ô **`Auto PO`**.
> 2. **Business Partner** (Role `FLVN01` — Purchasing Data): Phải tick ô **`Auto PO`**.
> 3. **Source of Supply** hợp lệ tồn tại (Info Record / Contract) và **đã được gán** vào dòng PR.
> 4. Nếu PR sinh ra từ MRP: **Source List (`ME01`)** phải có dòng nguồn cung hợp lệ và thiết lập **MRP = `1`** (hoặc `2` cho Scheduling Agreement).

### 💡 Ví dụ cụ thể (Bài 8.2)
> **Tiếp nối PR `10000901` (5.000 cái Ốc vít M8 × 500 VNĐ = `2.500.000 VNĐ`):**
> - Trên `MM02` của `RM-OCVIT-M8`: đã tick **`Auto PO`**.
> - Trên `BP` của *Kim Khí Hùng Cường (`100005`)*: đã tick **`Auto PO`**.
> - 23:00 tối (1 tiếng sau MRP), hệ thống chạy tự động **`ME59N`** (Background Job):
>   - SAP quét thấy PR `10000901` đã có sẵn nguồn cung `BP 100005` + thỏa mãn đủ 2 dấu tick `Auto PO`.
>   - SAP **tự động chuyển PR `10000901` thành PO `4500000888`** (5.000 cái × 500 VNĐ = `2.500.000 VNĐ`) và tự động bắn Email đặt hàng sang *Kim Khí Hùng Cường* ngay trong đêm!
> - Sáng hôm sau Chị Lan đi làm mở máy lên thấy PO đã được phát hành xong xuôi — **0 phút thao tác thủ công!**

---

## Bài 8.3: Evaluated Receipt Settlement — ERS (Tự động Quyết toán Hóa đơn — `MRRL`)

### 1. ERS là gì? Tại sao cực kỳ đỉnh cao?
Trong quy trình thường, Kế toán mất rất nhiều thời gian chờ hóa đơn giấy/PDF từ NCC, nhập liệu `MIRO`, rồi xử lý chênh lệch giá/số lượng.

Với **ERS — Evaluated Receipt Settlement (`MRRL` / Fiori App: *Schedule Supplier Invoice Jobs*)**:
- **NCC KHÔNG CẦN GỬI HÓA ĐƠN!**
- Hai bên thỏa thuận trước rằng: *Công ty mua hàng nhận thực tế bao nhiêu (trên GR) thì cứ lấy **Số lượng thực nhập (GR) × Đơn giá đã chốt trên PO** để tự tạo Hóa đơn và trả tiền luôn!*
- **Lợi ích khổng lồ:**
  - Triệt tiêu **100% chênh lệch giá và số lượng** (Zero Invoice Variance!).
  - Cắt giảm cực mạnh nhân sự nhập liệu kế toán AP.
  - NCC nhận tiền nhanh, đúng hẹn, minh bạch (SAP tự gửi thông báo quyết toán *ERS Settlement Statement* cho NCC).

> **🔑 4 ĐIỀU KIỆN BẮT BUỘC ĐỂ CHẠY ERS (`MRRL`):**
> 1. **Business Partner** (Purchasing Data `FLVN01`): Bắt buộc tick **`GR-Based IV`** và **`AutoEvalGRSetmt Del.` (ERS)**.
> 2. **Purchase Order:** Phải có **Tax Code** (Mã thuế VAT), đơn giá chốt rõ ràng, và **KHÔNG** tick ô `No ERS` trên dòng PO.
> 3. **Goods Receipt (GR):** Hàng đã phải được nhập kho (`MIGO 101`) và là **Valuated GR**.
> 4. **Thỏa thuận pháp lý:** Hai bên đã ký thỏa thuận áp dụng quy trình ERS.

### 🖼️ Sơ đồ gốc từ SAP Learning (Bài 8.3 — Evaluated Receipt Settlement)

**Hình 25.1:** *Sơ đồ quy trình Quyết toán tự động ERS (không cần hóa đơn từ NCC)*  
![Sơ đồ quy trình Quyết toán tự động ERS (không cần hóa đơn từ NCC)](./images/sap-official/u08-25-creating-invoices-automatically--fig1.png)

**Hình 25.2:** *Tiêu chí gom nhóm chứng từ GR khi chạy ERS (theo Vendor, Delivery, PO hoặc từng dòng Item)*  
![Tiêu chí gom nhóm chứng từ GR khi chạy ERS (theo Vendor, Delivery, PO hoặc từng dòng Item)](./images/sap-official/u08-25-creating-invoices-automatically--fig2.png)

### 💡 Ví dụ cụ thể (Bài 8.3)
> **Tiếp nối PO `4500000888` (5.000 cái Ốc vít M8 × 500 VNĐ, Tax Code `V1` = 10%, NCC `BP 100005` đã bật `GR-Based IV` + `ERS`):**
> 1. Sáng 03/12, *Kim Khí Hùng Cường* giao hàng. Thủ kho đếm thực tế có **`4.900 cái`** (thiếu 100 cái) → Nhập **`MIGO` (101)** đúng **`4.900 cái`** → Nợ Kho `2.450.000` / Có GR/IR `2.450.000`.
> 2. Cuối tuần (Thứ Sáu), Kế toán chạy giao dịch **`MRRL`** (*Evaluated Receipt Settlement*) cho NCC `100005` (hoặc chạy tự động theo lịch):
>    - SAP quét chứng từ GR `4.900 cái` × Đơn giá PO `500 VNĐ` = `2.450.000 VNĐ` + VAT 10% (`245.000 VNĐ`) = **`2.695.000 VNĐ`**.
>    - SAP **tự động Post chứng từ Hóa đơn (`5105600999`)** với bút toán:
>      - **Nợ TK GR/IR (`WRX`):** `2.450.000`
>      - **Nợ TK Thuế VAT (`VST`):** `245.000`
>      - **Có Phải trả Kim Khí Hùng Cường (`BP 100005`):** `2.695.000`
>    - Đồng thời SAP tự gửi Email phiếu quyết toán ERS sang *Kim Khí Hùng Cường* báo: *"Chúng tôi đã nhận 4.900 cái và chốt thanh toán 2.695.000 VNĐ"*! Không một lỗi sai lệch, không cần kế toán gõ `MIRO`!

---

## 📝 Tóm tắt Ôn nhanh Unit 08
- **Chuỗi tự động hoàn hảo:** `MD01N` (MRP Live tạo PR + gán nguồn cung) → `ME59N` (Auto PO) → `MIGO` (Thủ kho nhập kho) → `MRRL` (ERS tự tạo Hóa đơn).
- **Auto PO** cần tick ở **cả 2 nơi**: *Material Master (Purchasing View)* **VÀ** *Business Partner (Purchasing Data)*.
- **ERS** cần bật **`GR-Based IV` + `ERS`** trên Business Partner, có **Tax Code** trên PO, và **đã Post GR**.

## ✅ Câu hỏi tự kiểm tra (Self-Check Quiz)
1. Nếu bạn đã tick `Auto PO` trên Material Master nhưng **quên tick `Auto PO` trên Business Partner**, khi chạy `ME59N` thì PR có tự động chuyển thành PO không?
2. Trong quy trình **ERS (`MRRL`)**, hệ thống căn cứ vào dữ liệu từ 2 chứng từ nào để tự động tạo Hóa đơn?
3. Với MRP Type **`VB`** (Reorder Point), khi nào hệ thống mới tạo Purchase Requisition?

<details>
<summary>👉 Bấm để xem đáp án</summary>

1. **Không!** Bắt buộc phải tick `Auto PO` trên **cả Material Master và Business Partner** (cùng với nguồn cung hợp lệ đã gán trên PR).
2. Căn cứ vào **Purchase Order** (lấy đơn giá, mã thuế, điều khoản) và **Goods Receipt** (lấy số lượng thực nhận).
3. Khi tổng tồn kho khả dụng (Warehouse Stock + các đơn đang về) **tụt xuống dưới mức Reorder Point**.
</details>
