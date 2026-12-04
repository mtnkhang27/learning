# Unit 04: Master Data in Procurement
*(Dữ liệu Chủ trong Mua hàng & Định giá Tồn kho)*

> **Thuộc khóa học:** SAP S4500 — *Business Processes in SAP S/4HANA Sourcing and Procurement*  
> **Mục tiêu bài học:** Hiểu sâu 4 trụ cột Dữ liệu chủ giúp mọi giao dịch mua hàng chạy mượt mà và tự động: **Business Partner (BP)**, **Material Master**, **Purchasing Info Record (PIR)** và **Material Valuation (Giá chuẩn `S` vs Bình quân gia quyền `V`)**.

![4 Khối Dữ liệu Chủ & Định giá Tồn kho trong MM](./images/04-master-data-relationships.png)

---

## Bài 4.1: Maintaining Business Partner Master Data (Quản lý Nhà cung cấp — BP)

### 1. Sự thay đổi lớn nhất của SAP S/4HANA: Business Partner (BP)
Ở SAP ECC cũ, ta dùng nhiều T-Code riêng rẽ (`XK01`, `MK01`, `FK01` cho Vendor; `XD01` cho Customer). Lên **SAP S/4HANA**, toàn bộ được hợp nhất vào một đối tượng duy nhất là **Business Partner (T-Code: `BP` / Fiori App: *Manage Business Partner Master Data*)** thông qua kiến trúc **CVI (Customer-Vendor Integration)**.

### 2. Dữ liệu Nhà cung cấp chia làm 3 cấp độ theo BP Roles
| Cấp độ dữ liệu | Cấp Tổ chức | BP Role chuẩn | Thông tin điển hình |
| :--- | :--- | :---: | :--- |
| **1. General Data** *(Thông tin chung)* | **Client** | `000000` *(Business Partner Gen.)* | Tên công ty, Địa chỉ, Mã số thuế, Email, Số tài khoản ngân hàng |
| **2. FI / Accounting Data** *(Thông tin Kế toán)* | **Company Code** | `FLVN00` *(Supplier Fin. Accounting)* | **Reconciliation Account** (VD: `331100`), Payment Terms (VD: trả sau 30 ngày), Phương thức thanh toán |
| **3. Purchasing Data** *(Thông tin Mua hàng)* | **Purchasing Organization** | `FLVN01` *(Supplier Purchasing)* | Đồng tiền đặt hàng (`VND`/`USD`), Incoterms (`CIF`, `FOB`), tick **GR-Based IV**, tick **Auto PO**, tick **ERS** |

### 🖼️ Sơ đồ gốc từ SAP Learning (Bài 4.1 — Business Partner)

**Hình 8.1:** *Tổng quan vị trí của Master Data trong toàn bộ quy trình mua hàng*  
![Tổng quan vị trí của Master Data trong toàn bộ quy trình mua hàng](./images/sap-official/u04-08-maintaining-business-partner-mas-fig1.png)

**Hình 8.2:** *Cơ chế liên kết Tài khoản đối chiếu (Reconciliation Account) giữa Supplier và Sổ cái G/L*  
![Cơ chế liên kết Tài khoản đối chiếu (Reconciliation Account) giữa Supplier và Sổ cái G/L](./images/sap-official/u04-08-maintaining-business-partner-mas-fig2.png)

**Hình 8.3:** *So sánh Nhà cung cấp thường (Normal Supplier) vs Nhà cung cấp vãng lai (One-Time Supplier)*  
![So sánh Nhà cung cấp thường (Normal Supplier) vs Nhà cung cấp vãng lai (One-Time Supplier)](./images/sap-official/u04-08-maintaining-business-partner-mas-fig3.png)

### 💡 Ví dụ cụ thể (Bài 4.1)
> **Tình huống tại Công ty Việt Tech:** Công ty ký hợp tác với nhà cung cấp mới — **Công ty TNHH Pin Minh Phát**.
> - Bộ phận Master Data mở T-Code **`BP`** → tạo Organization mới → SAP sinh mã **`BP 100001`**:
>   1. Ở Role **`000000` (General):** Nhập tên *"Công ty TNHH Pin Minh Phát"*, địa chỉ KCN Bắc Thăng Long, MST `0101234567`, STK Vietcombank.
>   2. Chuyển sang Role **`FLVN00` (FI)** → chọn Company Code `1010`: Gán Reconciliation Account = `331100` (Phải trả NCC nội địa), Payment Terms = `0002` (Trả trong 30 ngày).
>   3. Chuyển sang Role **`FLVN01` (MM)** → chọn Purchasing Org `1010`: Order Currency = `VND`, Incoterms = `DDP` (Giao tận kho), tick **`GR-Based IV`** (bắt buộc nhập kho mới được nhập hóa đơn).
> - *Lợi ích của BP:* Sau này nếu Minh Phát mua lại xe đạp điện của Việt Tech, ta **không cần tạo mã mới**, chỉ cần gắn thêm Role Khách hàng (`FLCU00` / `FLCU01`) vào chính mã `BP 100001`!

---

## Bài 4.2: Maintaining Material Master Data (Quản lý Dữ liệu Vật tư)

### 1. Cấu trúc theo Views & Organizational Levels
Một mã vật tư có hàng trăm trường thông tin, được chia cho nhiều phòng ban cùng sử dụng (Mua hàng, Kho, Kế toán, Sản xuất, Bán hàng). SAP chia thành các **Views** và gắn với đúng cấp tổ chức để **không bị nhập trùng dữ liệu**:

- **Cấp Client (dùng chung toàn tập đoàn):** *Basic Data 1 & 2* (Tên vật tư, Đơn vị tính cơ bản `Base UoM`, Material Group, Trọng lượng).
- **Cấp Plant (khác nhau giữa từng nhà máy):**
  - *Purchasing:* Purchasing Group, Order Unit, Purchasing Value Key, tick `Auto PO`, tick `Source List`.
  - *MRP 1–4:* MRP Type (`ND`, `VB`, `PD`), Reorder Point, Lot Size.
  - ***Accounting 1 & 2:*** **Valuation Class** (quyết định tài khoản kế toán tự động!), **Price Control (`S` hoặc `V`)**, Standard Price / Moving Average Price.
- **Cấp Storage Location:** *Plant Data / Storage 1* (Vị trí kệ `Storage Bin`, nhiệt độ bảo quản).

### 2. Material Type (Loại vật tư) quyết định điều gì?
Material Type (VD: `ROH` Nguyên vật liệu, `HALB` Bán thành phẩm, `FERT` Thành phẩm, `HAWA` Hàng thương mại, `NLAG` Hàng không lưu kho) kiểm soát:
- Dải số mã vật tư (Number Range)
- Các Views nào được phép hiển thị (VD: `ROH` không có Sales View; `FERT` thường không có Purchasing View)
- Có quản lý số lượng (Quantity Update) và giá trị (Value Update) theo Plant hay không
- Nhóm tài khoản được phép chọn (**Account Category Reference → Valuation Class**).

### 🖼️ Sơ đồ gốc từ SAP Learning (Bài 4.2 — Material Master)

**Hình 9.1:** *Các phòng ban cùng khai thác chung một Material Master (MM, SD, PP, FI, QM, WM)*  
![Các phòng ban cùng khai thác chung một Material Master (MM, SD, PP, FI, QM, WM)](./images/sap-official/u04-09-maintaining-material-master-data-fig1.png)

**Hình 9.2:** *Trình tự màn hình nhập liệu khi tạo Material Master (Chọn Views & Org Levels)*  
![Trình tự màn hình nhập liệu khi tạo Material Master (Chọn Views & Org Levels)](./images/sap-official/u04-09-maintaining-material-master-data-fig2.png)

**Hình 9.3:** *Quy trình mở rộng (Extend) một Material Master sang Plant / Storage Location mới*  
![Quy trình mở rộng (Extend) một Material Master sang Plant / Storage Location mới](./images/sap-official/u04-09-maintaining-material-master-data-fig3.png)

**Hình 9.4:** *Cơ chế Valuation Class trong Material Master nối tự động sang Tài khoản Sổ cái (OBYC)*  
![Cơ chế Valuation Class trong Material Master nối tự động sang Tài khoản Sổ cái (OBYC)](./images/sap-official/u04-09-maintaining-material-master-data-fig4.png)

### 💡 Ví dụ cụ thể (Bài 4.2)
> **Tình huống tại Công ty Việt Tech:** Cần tạo mã vật tư cho **Pin Lithium 48V (`RM-PIN-48V`)** để mua về sản xuất tại Nhà máy Hà Nội (`Plant 1010`).
> - Mở `MM01` (hoặc Fiori *Manage Product Master Data*), chọn **Material Type = `ROH` (Raw Material)**:
>   - **Basic Data 1 (Client):** Mô tả *"Pin Lithium 48V 20Ah"*, Base UoM = `PC` (Cái), Material Group = `L01` (Linh kiện điện).
>   - **Purchasing (Plant 1010):** Purchasing Group = `001` (Nhóm Chị Lan), Order Unit = `BOX` (1 BOX = 10 PC).
>   - **Plant Data/Storage 1 (Plant 1010, SLoc 101A):** Storage Bin = `KỆ-A01`.
>   - **Accounting 1 (Plant 1010):** Valuation Class = `3000` (Nguyên vật liệu → tự nối vào TK `152100`), Price Control = **`V`** (Bình quân gia quyền).

---

## Bài 4.3: Maintaining Purchasing Info Records (Bản ghi Thông tin Mua hàng — PIR)

### 1. PIR là gì?
**Purchasing Info Record (`ME11` / *Manage Purchasing Info Records*)** là hồ sơ kết nối riêng giữa **1 Nhà cung cấp + 1 Vật tư** (ở cấp Purchasing Org, có thể chi tiết tới cấp Plant).

- **Chức năng chính:** Lưu sẵn **Giá mua ròng (Net Price)**, chiết khấu theo bậc số lượng (**Scales**), thời gian giao hàng dự kiến (**Planned Delivery Time**), số lượng đặt tối thiểu, và mã hàng riêng của NCC.
- **Tác dụng:** Khi Buyer gõ mã NCC + mã Vật tư trên PO, SAP **tự động điền giá và điều khoản** từ PIR sang PO!
- **4 loại PIR:** *Standard* (mua thường), *Subcontracting* (gia công), *Pipeline* (điện/nước/khí qua đường ống), *Consignment* (hàng ký gửi).

### 🖼️ Sơ đồ gốc từ SAP Learning (Bài 4.3 — Purchasing Info Record)

**Hình 10.1:** *Các cấp dữ liệu của Purchasing Info Record (General / Purchasing Org / Plant)*  
![Các cấp dữ liệu của Purchasing Info Record (General / Purchasing Org / Plant)](./images/sap-official/u04-10-maintaining-purchasing-info-reco-fig1.png)

**Hình 10.2:** *So sánh Điều kiện giá phụ thuộc thời gian (Time-Dependent) vs không phụ thuộc thời gian*  
![So sánh Điều kiện giá phụ thuộc thời gian (Time-Dependent) vs không phụ thuộc thời gian](./images/sap-official/u04-10-maintaining-purchasing-info-reco-fig2.png)

**Hình 10.3:** *Bảng sơ đồ tính giá (Calculation Schema — Giá gốc, Chiết khấu, Phí vận chuyển → Giá ròng)*  
![Bảng sơ đồ tính giá (Calculation Schema — Giá gốc, Chiết khấu, Phí vận chuyển → Giá ròng)](./images/sap-official/u04-10-maintaining-purchasing-info-reco-fig3.png)

### 💡 Ví dụ cụ thể (Bài 4.3)
> **Tình huống tại Công ty Việt Tech:** Chị Lan đã chốt bảng giá Pin `RM-PIN-48V` với **Minh Phát (`BP 100001`)** cho `POrg 1010 / Plant 1010`:
> - Mở `ME11` tạo **Info Record `5300000012`** (Loại *Standard*):
>   - Planned Delivery Time: **`5 ngày`**
>   - Standard Quantity: **`100 cái`**
>   - **Scales (Giá bậc thang):**
>     - Mua từ `1` cái → Giá **`2.000.000 VNĐ/cái`**
>     - Mua từ `500` cái trở lên → Giảm còn **`1.850.000 VNĐ/cái`**
> - **Kết quả:** Lần sau khi chị Lan tạo PO đặt **600 cái** từ Minh Phát, SAP tự động nhảy giá **`1.850.000 VNĐ`** mà chị không phải nhớ hay gõ tay! Nếu có giá mới trên PO và chị tick **`Info Update`**, SAP tự cập nhật ngược lại vào PIR.

---

## Bài 4.4: Analyzing Material Valuation (Phân tích Định giá Vật tư: `S` vs `V`)

Đây là kiến thức **SIÊU QUAN TRỌNG** cả khi đi làm lẫn đi thi chứng chỉ SAP MM!

| Tiêu chí | Price Control `S` — **Standard Price** *(Giá chuẩn)* | Price Control `V` — **Moving Average Price** *(Bình quân gia quyền)* |
| :--- | :--- | :--- |
| **Cách tính giá trị kho** | Luôn nhân với **1 mức giá chuẩn cố định** | Tự tính lại sau mỗi lần GR/IR: `MAP = Tổng giá trị kho / Tổng SL tồn` |
| **Thường dùng cho** | Thành phẩm (`FERT`), Bán thành phẩm (`HALB`) | Nguyên vật liệu (`ROH`), Hàng thương mại (`HAWA`) |
| **Khi Giá PO ≠ Giá kho** | Kho vẫn ghi theo **Giá chuẩn `S`**; phần chênh lệch đưa vào **TK Price Difference (`PRD`)** | Kho ghi nhận theo **Giá thực tế PO**, đơn giá `MAP` tăng/giảm theo |

### 🖼️ Sơ đồ gốc từ SAP Learning (Bài 4.4 — Material Valuation)

**Hình 11.1:** *Quan hệ chứng từ khi có biến động kho (Goods Movement → Material Doc + Accounting Doc)*  
![Quan hệ chứng từ khi có biến động kho (Goods Movement → Material Doc + Accounting Doc)](./images/sap-official/u04-11-analyzing-material-valuation-fig1.png)

**Hình 11.2:** *Ví dụ thực tế Material Document và Accounting Document sinh đồng thời lúc GR*  
![Ví dụ thực tế Material Document và Accounting Document sinh đồng thời lúc GR](./images/sap-official/u04-11-analyzing-material-valuation-fig2.png)

**Hình 11.3:** *Ví dụ thực tế Invoice Document và Accounting Document sinh đồng thời lúc MIRO*  
![Ví dụ thực tế Invoice Document và Accounting Document sinh đồng thời lúc MIRO](./images/sap-official/u04-11-analyzing-material-valuation-fig3.png)

**Hình 11.4:** *Ví dụ định giá Moving Average Price (V) — Bước 1: Tồn đầu 100 cái giá 2.00*  
![Ví dụ định giá Moving Average Price (V) — Bước 1: Tồn đầu 100 cái giá 2.00](./images/sap-official/u04-11-analyzing-material-valuation-fig4.png)

**Hình 11.5:** *Ví dụ định giá Moving Average Price (V) — Bước 2: Nhập thêm 100 cái giá 2.40 → MAP tăng thành 2.20*  
![Ví dụ định giá Moving Average Price (V) — Bước 2: Nhập thêm 100 cái giá 2.40 → MAP tăng thành 2.20](./images/sap-official/u04-11-analyzing-material-valuation-fig5.png)

**Hình 11.6:** *Ví dụ định giá Standard Price (S) — Số dư đầu kỳ trên tài khoản Tồn kho, GR/IR và NCC*  
![Ví dụ định giá Standard Price (S) — Số dư đầu kỳ trên tài khoản Tồn kho, GR/IR và NCC](./images/sap-official/u04-11-analyzing-material-valuation-fig6.png)

**Hình 11.7:** *Ví dụ định giá Standard Price (S) — Tác động bút toán chênh lệch giá (PRD) khi GR*  
![Ví dụ định giá Standard Price (S) — Tác động bút toán chênh lệch giá (PRD) khi GR](./images/sap-official/u04-11-analyzing-material-valuation-fig7.png)

### 💡 Ví dụ cụ thể bằng con số (Bài 4.4 — So sánh `S` và `V`)
> **Giả sử đầu kỳ kho đang có `100 cái` vật tư, đơn giá `100.000 VNĐ/cái` → Tổng giá trị kho = `10.000.000 VNĐ`.**  
> Nay ta mua thêm **`100 cái`** với giá PO mới tăng lên **`120.000 VNĐ/cái`** (Tổng tiền PO = `12.000.000 VNĐ`). Khi **Goods Receipt (GR)** 100 cái này:
>
> #### Trường hợp A: Vật tư dùng Moving Average Price (`V`)
> - **Bút toán GR:**
>   - Nợ TK Tồn kho (`BSX`): **`12.000.000`** *(đúng bằng giá PO)*
>   - Có TK GR/IR (`WRX`): `12.000.000`
> - **Tồn kho sau GR:** Tổng SL = `200 cái` | Tổng giá trị = `10tr + 12tr = 22.000.000 VNĐ`
> - **Đơn giá MAP mới:** `22.000.000 / 200` = **`110.000 VNĐ/cái`** *(tự động cập nhật trong Accounting 1 View!)*.
>
> #### Trường hợp B: Vật tư dùng Standard Price (`S` = `100.000 VNĐ/cái`)
> - **Bút toán GR:**
>   - Nợ TK Tồn kho (`BSX`): **`10.000.000`** *(100 cái × giá chuẩn 100k)*
>   - Nợ TK Chênh lệch giá (`PRD`): **`2.000.000`** *(lỗ do mua đắt hơn giá chuẩn)*
>   - Có TK GR/IR (`WRX`): `12.000.000` *(theo giá PO)*
> - **Tồn kho sau GR:** Tổng SL = `200 cái` | Tổng giá trị = `20.000.000 VNĐ` | Đơn giá kho **vẫn giữ nguyên `100.000 VNĐ/cái`**.

---

## 📝 Tóm tắt Ôn nhanh Unit 04
- **BP (`BP`):** 3 Role cốt lõi = `000000` (General/Client), `FLVN00` (FI/CoCode), `FLVN01` (MM/POrg).
- **Material Master (`MM01`):** Chia Views theo cấp tổ chức; **Valuation Class** là chìa khóa nối MM với Sổ cái FI.
- **PIR (`ME11`):** Kết nối 1 NCC + 1 Vật tư → lưu giá, chiết khấu bậc thang, lead time.
- **Valuation:** `V` (MAP) tự tính lại đơn giá sau mỗi giao dịch mua; `S` (Standard) đẩy chênh lệch giá vào tài khoản **`PRD`**.

## ✅ Câu hỏi tự kiểm tra (Self-Check Quiz)
1. Trong SAP S/4HANA, để nhập thông tin *Order Currency* và *Incoterms* của Nhà cung cấp, bạn chọn BP Role nào?
2. Kho có 10 cái tồn đầu giá MAP = 50k. Nhập thêm 10 cái giá PO = 70k. Đơn giá MAP mới là bao nhiêu?
3. Nếu vật tư có Price Control = `S` (giá chuẩn 50k) và ta mua giá 70k, khoản chênh lệch 20k/cái đi vào tài khoản nào lúc GR?

<details>
<summary>👉 Bấm để xem đáp án</summary>

1. **`FLVN01`** (*Supplier — Purchasing*, ở cấp Purchasing Organization).
2. `(10 × 50k + 10 × 70k) / 20` = **`60k/cái`**.
3. Tài khoản **Price Difference (`PRD`)** (ghi bên Nợ vì mua cao hơn giá chuẩn).
</details>
