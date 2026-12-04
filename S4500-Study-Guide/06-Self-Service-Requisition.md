# Unit 06: Self-Service Requisition
*(Mua hàng Tự phục vụ cho Nhân viên — Employee Self-Service)*

> **Thuộc khóa học:** SAP S4500 — *Business Processes in SAP S/4HANA Sourcing and Procurement*  
> **Mục tiêu bài học:** Hiểu quy trình **Self-Service Procurement (SSP)** trên SAP Fiori giúp nhân viên bình thường tự đặt mua văn phòng phẩm/thiết bị như đi siêu thị online, tự xác nhận nhận hàng (*Confirm Receipt of Goods*) và giảm tải tối đa cho Phòng Mua hàng.

![Quy trình Mua hàng Tự phục vụ cho Nhân viên](./images/06-self-service-requisition.png)

---

## Bài 6.1: Performing a Self-Service Process (Tạo Yêu cầu Mua hàng Tự phục vụ)

### 1. Self-Service Requisition giải quyết bài toán gì?
Trong doanh nghiệp lớn, hằng ngày có hàng trăm yêu cầu lặt vặt (chuột máy tính, ghế văn phòng, bút bi, màn hình phụ...) gửi về Phòng Mua hàng qua email/Zalo, khiến Buyer bị ngập đầu, còn nhân viên thì dễ tự ý mua ngoài đắt đỏ (**Maverick Buying**).

SAP S/4HANA giải quyết bằng bộ ứng dụng Fiori **Employee Self-Service (SSP)**:
- **Giao diện giống Shopee/Amazon:** Nhân viên mở app ***Create Purchase Requisition*** (hoặc *My Purchase Requisitions - New*), tìm kiếm sản phẩm trong **Catalog** (có sẵn ảnh, giá đã đàm phán từ Hợp đồng/PIR) rồi bấm **Add to Cart**.
- **Hàng ngoài danh mục (Free-Text Item):** Nếu món hàng không có trong Catalog, nhân viên chọn *Create Own Item*, tự gõ mô tả, số lượng, giá ước tính và đính kèm file báo giá.
- **Default Settings for Users:** Quản trị viên cài sẵn cho mỗi nhân viên các giá trị mặc định (*Company Code, Plant, Purchasing Group, Cost Center, Account Assignment = K*) → nhân viên **không cần hiểu kỹ thuật SAP** vẫn đặt hàng đúng chuẩn kế toán!
- **Flexible Workflow:** Sau khi bấm *Order*, hệ thống tự động gửi yêu cầu sang app ***My Inbox*** của Trưởng phòng duyệt (nếu vượt hạn mức). Sau khi duyệt, nếu món hàng nằm trong Catalog đã có sẵn nguồn cung → **SAP có thể tự động chuyển thành PO luôn mà Buyer không cần chạm tay!**

### 🖼️ Hình minh họa gốc từ SAP Learning (Bài 6.1 — Self-Service Fiori)

**Hình 16.1:** *Giao diện app My Purchase Requisitions trên Fiori: Create Item, Create Limit Item, My Catalogs và cột Status*  
![Giao diện app My Purchase Requisitions trên Fiori: Create Item, Create Limit Item, My Catalogs và cột Status](./images/sap-official/u06-16-performing-a-self-service-proces-fig1.png)

### 💡 Ví dụ cụ thể (Bài 6.1)
> **Tình huống tại Công ty Việt Tech:** **Bạn Minh** (Nhân viên phòng Marketing — không biết gì về T-Code SAP) cần mua **1 Màn hình Dell 27 inch** và **1 Giá đỡ laptop** cho góc làm việc.
> 1. Bạn Minh đăng nhập Fiori Launchpad → mở app ***Create Purchase Requisition***.
> 2. **Món 1 (Catalog Item):** Gõ *"Dell 27"* vào thanh tìm kiếm → thấy đúng mẫu *Màn hình Dell P2725H* có giá đã đàm phán sẵn trong hợp đồng với Công ty Tin học Phong Vũ (`5.500.000 VNĐ`) → bấm **Add to Cart**.
> 3. **Món 2 (Free-Text Item):** Tìm *"Giá đỡ laptop nhôm"* không có trong Catalog → Minh bấm **Create Own Item**, nhập mô tả *"Giá đỡ laptop nhôm gập gọn"*, Material Group `IT-ACC`, số lượng `1`, giá ước tính `450.000 VNĐ`.
> 4. Minh bấm xem Giỏ hàng (Cart): hệ thống đã **tự động điền sẵn** `Plant 1010`, `Account Assignment = K`, `Cost Center = CC-MKT` nhờ *Default Settings*. Minh bấm **Order** → sinh **PR số `10000188`**.
> 5. **Phê duyệt & Tạo PO:**
>    - Tổng PR = `5.950.000 VNĐ` (> 5 triệu) → **Flexible Workflow** đẩy sang ***My Inbox*** của Trưởng phòng Marketing. Trưởng phòng bấm **Approve** ngay trên điện thoại.
>    - Món 1 (Màn hình Dell từ Catalog) được hệ thống **tự động chuyển thành PO `4500000310`** gửi thẳng tới Phong Vũ!
>    - Món 2 (Free-Text) xuất hiện trên danh sách chờ của Anh Nam (Buyer nhóm IT) trong app ***Process Purchase Requisitions*** để anh Nam chọn nhà cung cấp và tạo PO `4500000311`.

---

## Bài 6.2: Confirming a Goods Receipt (Nhân viên tự Xác nhận Nhận hàng)

### 1. Tại sao nhân viên tự xác nhận nhận hàng?
Với hàng hóa gián tiếp (văn phòng phẩm, chuột, màn hình), shipper thường giao thẳng lên bàn làm việc ở văn phòng chứ không đưa vào kho xưởng sản xuất. Do đó, chính người đặt mua (Requester) là người biết rõ nhất hàng đã tới đủ và nguyên vẹn chưa!

- **Fiori App:** ***Confirm Receipt of Goods*** (hoặc bấm trực tiếp từ app ***My Purchase Requisitions***).
- **Cơ chế phía sau (Behind the scenes):** Khi nhân viên bấm **Confirm**, SAP S/4HANA **tự động tạo một chứng từ Goods Receipt (`MIGO`, MvT `101`)** ở tầng lõi! Nếu là Valuated GR, bút toán **Nợ TK Chi phí phòng ban / Có TK GR/IR** tự động ghi nhận ngay lập tức, mở đường cho Kế toán thanh toán hóa đơn ở bước `MIRO`.
- **Hỗ trợ đổi/trả hàng (Return):** Nếu màn hình bị vỡ, nhân viên cũng có thể bấm *Return* ngay trên app để sinh chứng từ trả hàng (MvT `122`).

### 💡 Ví dụ cụ thể (Bài 6.2)
> **Tiếp nối đơn hàng của Bạn Minh (`PR 10000188` → `PO 4500000310`):**  
> Hai ngày sau, nhân viên giao hàng Phong Vũ mang **Màn hình Dell 27 inch** lên tận bàn làm việc của Minh ở tầng 5.
> 1. Minh mở hộp kiểm tra thấy màn hình sáng đẹp, không lỗi.
> 2. Minh mở Fiori app ***Confirm Receipt of Goods***, thấy ngay dòng PO `4500000310` (*Màn hình Dell P2725H — SL 1*).
> 3. Minh kiểm tra số lượng nhận = `1`, ghi chú *"Đã nhận đủ, nguyên seal"*, rồi bấm **Confirm** (Save).
> 4. **Hệ thống tự động làm phần khó phía sau:**
>    - Tạo **Material Document `5000000450`** (MvT `101`).
>    - Tạo **Accounting Document:** **Nợ Chi phí thiết bị IT (`641300` — `CC-MKT`): `5.500.000` / Có GR/IR (`331999`): `5.500.000`**.
>    - Trên app ***My Purchase Requisitions***, thanh tiến độ (*Process Flow*) của Minh chuyển xanh lá sang trạng thái **Goods Receipt Confirmed**! Kế toán nhận hóa đơn Phong Vũ là thanh toán được ngay.

---

## 📝 Tóm tắt Ôn nhanh Unit 06
- **Self-Service Requisition (SSP)** hướng đến **nhân viên phổ thông** mua hàng tiêu dùng/gián tiếp (Indirect Procurement) qua Fiori.
- Hỗ trợ 2 nguồn: **Catalog Items** (có sẵn giá/ảnh → tự động thành PO) và **Free-Text Items** (nhập tay → Buyer xử lý).
- **Default Settings for Users** là chìa khóa giúp người dùng không cần biết Plant, Cost Center, PGroup.
- App ***Confirm Receipt of Goods*** tạo ngầm chứng từ **Goods Receipt (MvT `101`)** chuẩn MM.

## ✅ Câu hỏi tự kiểm tra (Self-Check Quiz)
1. Khi nhân viên tạo yêu cầu mua hàng từ **Catalog** trong *Self-Service Requisition* và được duyệt, điều gì có thể xảy ra tiếp theo mà không cần Buyer thao tác?
2. Khi nhân viên bấm xác nhận trong app ***Confirm Receipt of Goods***, hệ thống SAP tạo ra loại chứng từ gì ở phía sau?

<details>
<summary>👉 Bấm để xem đáp án</summary>

1. Hệ thống có thể **tự động chuyển đổi PR thành Purchase Order (PO)** vì món hàng Catalog đã có sẵn thông tin Nhà cung cấp và đơn giá hợp lệ.
2. Tạo chứng từ **Goods Receipt** chuẩn (Material Document với Movement Type `101`, và Accounting Document nếu là Valuated GR).
</details>
