# Unit 02: Processes and Enterprise Structure in Procurement
*(Quy trình Mua hàng & Cấu trúc Doanh nghiệp trong SAP MM)*

> **Thuộc khóa học:** SAP S4500 — *Business Processes in SAP S/4HANA Sourcing and Procurement*  
> **Link bài gốc:** [Delineating Procurement Processes](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-sourcing-procurement/delineating-procurement-processes)  
> **Mục tiêu bài học:** Nắm trọn chu trình mua hàng 7 bước (Procure-to-Pay) và hiểu bản chất 6 đơn vị tổ chức (Enterprise Structure) cùng 3 mô hình Purchasing Organization trong SAP S/4HANA.

---

## Bài 2.1: Delineating Procurement Processes (Phân định Chu trình Mua hàng)

![Chu trình Mua hàng Chuẩn trong SAP S/4HANA](./images/02a-procurement-lifecycle.png)

Một quy trình mua hàng tiêu chuẩn (End-to-End Procurement / Procure-to-Pay — **P2P**) trong SAP S/4HANA gồm **7 giai đoạn cốt lõi**, nối liền giữa phân hệ **MM (Quản lý Vật tư)** và **FI (Tài chính Kế toán)**:

| Bước | Tên tiếng Anh | Ý nghĩa & Hành động trong SAP | T-Code / Fiori App | Phát sinh bút toán FI? |
| :---: | :--- | :--- | :--- | :---: |
| **1** | **Determination of Requirements** *(Xác định nhu cầu)* | Bộ phận sử dụng tạo yêu cầu mua hàng **Purchase Requisition (PR)** thủ công, hoặc hệ thống **MRP** tự tính toán dựa trên mức tồn kho. | `ME51N` / *Create Purchase Requisition* | ❌ Không |
| **2** | **Source Determination & Vendor Selection** *(Tìm & Chọn nguồn cung)* | Tìm NCC phù hợp từ Hợp đồng khung, Purchasing Info Record, Source List; hoặc gửi thư hỏi giá **RFQ** và so sánh báo giá (Quotation). | `ME41` / `ME47` / `ME49` | ❌ Không |
| **3** | **Purchase Order Processing** *(Xử lý đơn mua hàng)* | Chuyển PR/Báo giá thành **Purchase Order (PO)** — chứng từ có giá trị pháp lý gửi tới NCC. Dữ liệu được sao chép tự động để giảm nhập tay. | `ME21N` / *Manage Purchase Orders* | ❌ Không |
| **4** | **Purchase Order Monitoring** *(Theo dõi đơn hàng)* | Kiểm tra xác nhận đơn hàng (Order Acknowledgment), tiến độ giao hàng và gửi thư nhắc (Reminder/Expediter) khi NCC trễ hạn. | `ME91F` / *Monitor Purchase Order Items* | ❌ Không |
| **5** | **Goods Receipt / Service Entry** *(Nhận hàng / Nghiệm thu dịch vụ)* | Khi hàng về kho, thủ kho nhập kho tham chiếu số PO (Goods Receipt). Hệ thống tự kiểm tra số lượng, tăng tồn kho và cập nhật *PO History*. (Với dịch vụ: lập *Service Entry Sheet*). | `MIGO` (MvT `101`) / *Post Goods Receipt* | ✅ **CÓ** |
| **6** | **Invoice Verification** *(Kiểm tra & Nhập hóa đơn)* | Kế toán nhập hóa đơn NCC tham chiếu PO/GR. Hệ thống đối chiếu giá, số lượng, thuế (**3-Way Match**) và ghi nhận công nợ phải trả NCC. | `MIRO` / *Create Supplier Invoice* | ✅ **CÓ** |
| **7** | **Payment Processing** *(Thanh toán NCC)* | Bộ phận Tài chính (FI-AP) chạy lệnh thanh toán (tự động hoặc thủ công) để trả tiền và xóa công nợ (Clear Open Item) cho NCC. | `F110` / `F-53` | ✅ **CÓ** |

### 💡 Ví dụ cụ thể (Bài 2.1 — Toàn bộ 7 bước cho 1 đơn mua Pin)
> **Tình huống tại Công ty Xe đạp điện Việt Tech:** Xưởng lắp ráp chuẩn bị sản xuất lô 500 xe đạp điện mới nhưng kho chỉ còn 20 cục Pin Lithium 48V (`RM-PIN-48V`).
> 1. **Xác định nhu cầu:** Quản đốc xưởng lập **PR số `10000045`** trên `ME51N` đề nghị mua **500 cục** `RM-PIN-48V`, cần hàng ngày 15/12.
> 2. **Tìm & Chọn NCC:** Chị Lan (Buyer) kiểm tra thấy chưa có hợp đồng khung → gửi **RFQ** cho 3 NCC (Minh Phát, Đại An, Hoàng Gia). Sau khi so sánh báo giá trên `ME49`, **Công ty Pin Minh Phát (`BP 100001`)** thắng thầu với giá **2.000.000 VNĐ/cục**, giao sau 5 ngày.
> 3. **Tạo PO:** Chị Lan chuyển báo giá thành **PO số `4500000125`** (500 cục × 2.000.000 = **1 tỷ VNĐ**) và gửi Email chính thức cho Minh Phát.
> 4. **Theo dõi PO:** Ngày 13/12 chưa thấy xe giao hàng xác nhận → chị Lan chạy nhắc nhở (Reminder) xác nhận lịch xe tải tới sáng 15/12.
> 5. **Nhận hàng (GR):** Sáng 15/12, xe giao đủ 500 cục. Thủ kho dùng `MIGO` nhập kho tham chiếu PO `4500000125` → Tồn kho tăng +500 cục, Kế toán tự động ghi **Nợ TK Tồn kho 1 tỷ / Có TK GR/IR 1 tỷ**.
> 6. **Kiểm tra hóa đơn (IR):** Ngày 16/12, Minh Phát xuất hóa đơn điện tử 1 tỷ + VAT 10% (100 triệu) = **1,1 tỷ VNĐ**. Kế toán dùng `MIRO` nhập hóa đơn, SAP kiểm tra khớp 100% với PO & GR → ghi nhận công nợ phải trả Minh Phát **1,1 tỷ VNĐ**.
> 7. **Thanh toán:** Đến hạn 30 ngày (15/01), Kế toán Tài chính (FI-AP) chạy `F110` chuyển khoản **1,1 tỷ VNĐ** cho Minh Phát → Công nợ về 0. Kết thúc chu trình!

---

## Bài 2.2: Identifying Organizational Units in Procurement (Cấu trúc Tổ chức trong MM)

![Cấu trúc Tổ chức Doanh nghiệp trong MM](./images/02b-enterprise-structure.png)

Để SAP S/4HANA hiểu cách doanh nghiệp vận hành ngoài đời thực (ai là pháp nhân, nhà máy ở đâu, kho nào, ai đứng ra mua hàng), ta phải dựng **Enterprise Structure** gồm **6 đơn vị tổ chức**:

### 1. Chi tiết 6 Đơn vị Tổ chức (từ cao xuống thấp)

1. **Client *(Tập đoàn / Hệ thống)*:**
   - Cấp cao nhất về mặt kỹ thuật và thương mại trong SAP (VD: `Client 100`).
   - Dữ liệu lưu ở cấp Client (như thông tin chung của Vật tư, tên/địa chỉ Nhà cung cấp) có thể dùng chung cho mọi công ty bên trong.
2. **Company Code *(Pháp nhân / Công ty)*:**
   - Đơn vị tổ chức nhỏ nhất của Kế toán Tài chính (FI) — nơi lập **Bảng Cân đối Kế toán (Balance Sheet)** và **Báo cáo Kết quả Kinh doanh (P&L)** độc lập theo luật thuế.
   - *Quan hệ:* 1 Client có thể có **nhiều** Company Code (`1 : N`).
3. **Plant *(Nhà máy / Chi nhánh / Trung tâm phân phối)*:**
   - Đơn vị vận hành cốt lõi của Logistics — nơi sản xuất, lưu trữ vật tư, hoạch định nhu cầu (MRP) và **định giá tồn kho (Valuation Level khuyến nghị của SAP là cấp Plant)**.
   - *Quan hệ:* 1 Company Code có thể có **nhiều** Plant (`1 : N`), nhưng **1 Plant chỉ được thuộc DUY NHẤT 1 Company Code**!
4. **Storage Location — SLoc *(Vị trí kho)*:**
   - Chia nhỏ tồn kho bên trong 1 Plant (VD: Kho Nguyên liệu, Kho Thành phẩm, Kho Hàng lỗi).
   - *Quan hệ:* 1 Plant có **nhiều** SLoc (`1 : N`). Mã SLoc chỉ cần duy nhất trong phạm vi 1 Plant (Plant 1010 và Plant 1020 đều có thể có mã `0001`).
5. **Purchasing Organization — POrg *(Tổ chức Mua hàng)*:**
   - Đơn vị chịu trách nhiệm pháp lý và thương mại: đàm phán giá, điều khoản thanh toán, ký hợp đồng khung và phát hành PO với NCC.
   - Hỗ trợ **3 mô hình tổ chức** cực kỳ quan trọng:
     - **Plant-Specific (Phân tán theo nhà máy):** 1 POrg gán vào 1 Plant & 1 Company Code.
     - **Cross-Plant (Tập trung trong 1 công ty):** 1 POrg gán vào nhiều Plant thuộc cùng 1 Company Code.
     - **Cross-Company-Code (Tập trung toàn Tập đoàn):** 1 POrg gán vào nhiều Plant thuộc **nhiều Company Code khác nhau** → ⚠️ *Điều kiện bắt buộc:* POrg **KHÔNG được gán** vào bất kỳ Company Code nào!
6. **Purchasing Group *(Nhóm Mua hàng / Buyer)*:**
   - Đại diện cho 1 cá nhân hoặc 1 nhóm nhân viên mua hàng chịu trách nhiệm cho 1 nhóm mặt hàng nhất định (VD: Nhóm mua IT, Nhóm mua Linh kiện).
   - ⚠️ **Lưu ý bẫy thi:** Purchasing Group **KHÔNG** được gán cố định vào Purchasing Org hay Company Code nào trong Enterprise Structure — nó đứng độc lập để có thể linh hoạt chọn trên PR/PO và in thông tin liên hệ Buyer lên đơn hàng.

### 🖼️ Sơ đồ gốc từ SAP Learning (Bài 2.2 — Enterprise Structure)

**Hình 4.1:** *Cấp bậc tổ chức trong quy trình mua hàng: Client → Company Code → Plant → Storage Location → Purchasing Organization*  
![Cấp bậc tổ chức trong quy trình mua hàng: Client → Company Code → Plant → Storage Location → Purchasing Organization](./images/sap-official/u02-04-identifying-the-organizational-u-fig1.png)

**Hình 4.2:** *3 phương án gán Purchasing Organization (Plant-Specific / Cross-Plant / Cross-Company-Code)*  
![3 phương án gán Purchasing Organization (Plant-Specific / Cross-Plant / Cross-Company-Code)](./images/sap-official/u02-04-identifying-the-organizational-u-fig2.png)

**Hình 4.3:** *Vai trò và trách nhiệm của Purchasing Group trong SAP MM*  
![Vai trò và trách nhiệm của Purchasing Group trong SAP MM](./images/sap-official/u02-04-identifying-the-organizational-u-fig3.png)

### 💡 Ví dụ cụ thể (Bài 2.2 — Thiết kế sơ đồ cho Tập đoàn Việt Tech)
> Giả sử **Tập đoàn Việt Tech** (`Client 100`) mở rộng thành 2 công ty con:
> - **Company Code `1010`:** Công ty TNHH Xe đạp điện Việt Tech (Việt Nam)
>   - `Plant 1010`: Nhà máy lắp ráp Hà Nội → gồm `SLoc 101A` (Kho Linh kiện) và `SLoc 101B` (Kho Thành phẩm).
>   - `Plant 1020`: Kho phân phối TP.HCM → gồm `SLoc 102A` (Kho Phụ tùng) và `SLoc 102B` (Kho Bảo hành).
> - **Company Code `2010`:** Công ty TNHH Linh kiện Việt Tech Thái Lan
>   - `Plant 2010`: Nhà máy Bangkok → gồm `SLoc 201A` (Kho Nguyên liệu).
>
> **Cách gán Purchasing Organization ngoài đời thực:**
> - Nếu Việt Tech muốn **Phòng Mua hàng trung tâm tại Hà Nội (`POrg 1000`)** đứng ra đàm phán mua Pin Lithium số lượng lớn cho cả Nhà máy Hà Nội (`1010`), Kho HCM (`1020`) và cả Nhà máy Bangkok (`2010`) để lấy chiết khấu 15% → Ta dùng mô hình **Cross-Company-Code**: Gán `POrg 1000` vào 3 Plant (`1010`, `1020`, `2010`) và **ĐỂ TRỐNG** Company Code trên `POrg 1000`.
> - Còn các **Purchasing Group**: `001` (Chị Lan — Nhóm Pin & Động cơ), `002` (Anh Nam — Nhóm Văn phòng phẩm & IT). Chị Lan có thể tạo PO cho bất kỳ Plant nào khi cần!

---

## 📝 Tóm tắt Ôn nhanh Unit 02
- Chu trình P2P có **7 bước**: Nhu cầu (PR) → Nguồn cung (RFQ) → PO → Theo dõi PO → Nhận hàng (GR) → Hóa đơn (IR) → Thanh toán (FI).
- Bút toán Kế toán chỉ bắt đầu phát sinh từ **Bước 5 (GR)** trở đi.
- **1 Plant** chỉ thuộc **1 Company Code** duy nhất; **Purchasing Group** không gán vào bất kỳ đơn vị tổ chức nào.
- Muốn **Cross-Company-Code Purchasing**, phải **không gán** Purchasing Org vào Company Code.

## ✅ Câu hỏi tự kiểm tra (Self-Check Quiz)
1. Trong 7 bước của quy trình mua hàng, bước nào là bước **đầu tiên** phát sinh chứng từ Kế toán (Accounting Document)?
2. Một Purchasing Organization muốn mua hàng chung cho Plant `1010` (thuộc CoCode `1010`) và Plant `2010` (thuộc CoCode `2010`). Cần cấu hình gán Purchasing Organization này với Company Code như thế nào?
3. Purchasing Group có cần gán vào Purchasing Organization trong cấu trúc doanh nghiệp không?

<details>
<summary>👉 Bấm để xem đáp án</summary>

1. **Bước 5 — Goods Receipt (Nhận hàng)** (với hàng lưu kho hoặc hàng tiêu dùng có Valuated GR).
2. **Không gán** Purchasing Organization vào bất kỳ Company Code nào (chỉ gán trực tiếp vào Plant `1010` và Plant `2010`).
3. **Không!** Purchasing Group độc lập trong Enterprise Structure.
</details>
