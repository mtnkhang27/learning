# Unit 01: Understanding Navigation in SAP S/4HANA
*(Làm quen & Điều hướng trong SAP S/4HANA)*

> **Thuộc khóa học:** SAP S4500 — *Business Processes in SAP S/4HANA Sourcing and Procurement*  
> **Mục tiêu bài học:** Hiểu rõ 2 giao diện chính của SAP S/4HANA (**SAP Fiori Launchpad** và **SAP GUI**), phân biệt 3 loại ứng dụng Fiori, và thành thạo các mẹo điều hướng, tìm kiếm, phím tắt để làm việc nhanh như chuyên gia.

![Kiến trúc Giao diện SAP S/4HANA: SAP Fiori vs SAP GUI](./images/01-sap-fiori-vs-gui.png)

---

## Bài 1.1: Identifying the SAP Fiori User Experience (Giao diện SAP Fiori)

### 1. SAP Fiori Launchpad là gì?
Trong SAP S/4HANA, **SAP Fiori Launchpad** là cửa ngõ truy cập duy nhất (Single Entry Point) chạy trên trình duyệt web (máy tính, tablet, điện thoại). Giao diện được thiết kế theo **Vai trò công việc (Role-Based)** — nghĩa là nhân viên Mua hàng (Buyer) chỉ nhìn thấy các ô ứng dụng (Tiles) liên quan đến Mua hàng, còn Kế toán chỉ thấy các ô Kế toán.

- **Spaces & Pages (Không gian & Trang):** Thanh menu trên cùng chia công việc thành các *Space* (VD: *Purchasing*, *Inventory Management*), trong mỗi Space có các *Page* gom nhóm các *Tile* liên quan.
- **Enterprise Search (Biểu tượng kính lúp 🔍 trên thanh Shell Bar):** Thanh tìm kiếm toàn hệ thống — gõ số PO, tên nhà cung cấp hoặc mã vật tư để nhảy thẳng tới chứng từ mà không cần nhớ menu.
- **User Actions Menu (Avatar góc trên phải):** Dùng để chỉnh *Settings* (múi giờ, định dạng ngày/số thập phân), xem *App Finder* (tìm app ẩn chưa ghim ra màn hình chính), hoặc cá nhân hóa *Edit Current Page*.

### 2. Ba loại Ứng dụng (App Types) trong SAP Fiori

| Loại App | Mục đích sử dụng | Ví dụ trong SAP MM |
| :--- | :--- | :--- |
| **1. Transactional Apps** *(Ứng dụng Giao dịch)* | Thực hiện các tác vụ nghiệp vụ hằng ngày: tạo, sửa, duyệt chứng từ | *Manage Purchase Orders*, *Create Purchase Requisition*, *Post Goods Movement* |
| **2. Analytical Apps** *(Ứng dụng Phân tích)* | Hiển thị biểu đồ, chỉ số KPI theo thời gian thực ngay trên nền SAP HANA | *Procurement Overview*, *Purchasing Spend*, *Supplier Evaluation* |
| **3. Fact Sheets / Object Pages** *(Trang hồ sơ đối tượng)* | Xem thông tin tổng hợp 360° về một đối tượng và bấm xuyên sang chứng từ liên quan | Trang hồ sơ của 1 Nhà cung cấp (Supplier), 1 Mã vật tư (Material), hoặc 1 Đơn PO |

### 🖼️ Hình minh họa gốc từ SAP Learning (Bài 1.1)

**Hình 1.1:** *Các giao diện & công nghệ UI của SAP S/4HANA (Fiori Launchpad, GUI, On-Premise & Cloud)*  
![Các giao diện & công nghệ UI của SAP S/4HANA (Fiori Launchpad, GUI, On-Premise & Cloud)](./images/sap-official/u01-01-identifying-the-sap-fiori-user-e-fig1.png)

**Hình 1.2:** *Cách ghim ứng dụng thành Tile trên SAP Fiori Launchpad (Save as Tile)*  
![Cách ghim ứng dụng thành Tile trên SAP Fiori Launchpad (Save as Tile)](./images/sap-official/u01-01-identifying-the-sap-fiori-user-e-fig2.png)

**Hình 1.3:** *Mở trợ giúp người dùng (User Assistance / F1) ngay trên thanh Fiori*  
![Mở trợ giúp người dùng (User Assistance / F1) ngay trên thanh Fiori](./images/sap-official/u01-01-identifying-the-sap-fiori-user-e-fig3.png)

### 💡 Ví dụ cụ thể (Bài 1.1)
> **Tình huống tại Công ty Xe đạp điện Việt Tech:**  
> Sáng thứ Hai, **Chị Lan** (Nhân viên mua hàng — Role *Purchaser*) đăng nhập vào **SAP Fiori Launchpad** bằng trình duyệt Chrome:
> 1. Trên thanh **Spaces**, chị chọn không gian **Purchasing**.
> 2. Chị thấy một **Analytical Tile** có tên *Overdue Purchase Order Items* hiện số đỏ **`3`** — báo hiệu đang có 3 đơn hàng trễ giao.
> 3. Chị bấm vào thanh **Enterprise Search (🔍)**, chọn bộ lọc *Purchase Orders*, gõ số `4500000125` → hệ thống mở **Object Page** của đơn hàng đó, hiện rõ tên nhà cung cấp (*Công ty Pin Minh Phát*), lịch sử nhập kho, và nút chuyển sang **Transactional App** (*Manage Purchase Orders*) để chị sửa ngày giao hàng.

---

## Bài 1.2: Working with the SAP GUI (Làm việc với giao diện SAP GUI)

### 1. SAP GUI là gì và tại sao S/4HANA vẫn dùng?
**SAP GUI** là giao diện truyền thống dạng ứng dụng desktop (hoặc chạy dưới dạng **SAP GUI for HTML** ngay bên trong SAP Fiori). Các chuyên gia tư vấn (Consultant) và nhân sự xử lý nghiệp vụ phức tạp cực thích SAP GUI vì tốc độ gõ lệnh bằng **Transaction Code (T-Code)** siêu nhanh.

### 2. Các thành phần & Lệnh Command Field bắt buộc thuộc lòng

| Lệnh / Phím tắt | Chức năng | Ghi chú thực tế |
| :--- | :--- | :--- |
| **`/n` + T-Code** (VD: `/nME21N`) | Đóng màn hình hiện tại và mở T-Code mới | Nhanh nhất khi chuyển đổi màn hình |
| **`/o` + T-Code** (VD: `/oMIGO`) | Giữ nguyên màn hình hiện tại và mở thêm **cửa sổ (Session) mới** | Tối đa mở song song 6–16 session tùy cấu hình |
| **`/n`** | Quay về màn hình gốc *SAP Easy Access* | Thoát nhanh giao dịch đang mở |
| **`/nex`** | Đăng xuất khỏi SAP ngay lập tức **không hiện hộp thoại xác nhận** | ⚠️ Cẩn thận: Mất dữ liệu chưa lưu! |
| **`F1`** | Xem tài liệu hướng dẫn & thông số kỹ thuật (Table/Field) của ô đang đứng | Cực hữu ích cho SAP Consultant |
| **`F4`** | Mở danh sách giá trị gợi ý (Matchcode / Value Help) | Dùng khi không nhớ mã Plant, mã NCC |
| **`Favorites`** | Ghim các T-Code hay dùng lên đầu cây menu | Bật *Extras → Settings → Display technical names* để luôn thấy mã T-Code |

### 🖼️ Hình minh họa gốc từ SAP Learning (Bài 1.2)

**Hình 2.1:** *Giao diện SAP Logon & đăng nhập SAP GUI*  
![Giao diện SAP Logon & đăng nhập SAP GUI](./images/sap-official/u01-02-working-with-the-sap-gui-3-fig1.png)

### 💡 Ví dụ cụ thể (Bài 1.2)
> **Tình huống tại Công ty Việt Tech:**  
> **Anh Hùng** (Chuyên viên kho vận) đang mở màn hình xem đơn đặt hàng `ME23N` để kiểm tra PO số `4500000125`. Đúng lúc đó xe tải chở hàng tới cổng kho, anh cần mở thêm màn hình nhập kho `MIGO` nhưng **không muốn đóng** màn hình PO đang xem để tiện đối chiếu:
> 1. Anh đưa chuột lên ô **Command Field** (góc trên bên trái), gõ **`/oMIGO`** rồi nhấn `Enter`.
> 2. SAP mở ra một cửa sổ thứ 2 chạy `MIGO`, cửa sổ 1 vẫn giữ nguyên `ME23N`.
> 3. Tại ô *Storage Location*, anh Hùng không nhớ mã kho linh kiện là `101A` hay `101B` → anh nhấn phím **`F4`**, danh sách hiện lên `101A - Kho Linh kiện` → chọn và hoàn tất nhập kho!

---

## 📝 Tóm tắt Ôn nhanh Unit 01
- **SAP Fiori** = Giao diện Web hiện đại, theo vai trò (Role-based), gồm 3 loại app: *Transactional*, *Analytical*, *Fact Sheet/Object Page*.
- **SAP GUI** = Giao diện truyền thống dùng **T-Code** (`ME51N`, `ME21N`, `MIGO`, `MIRO`, `MM03`, `BP`).
- Nhớ cặp lệnh vàng: **`/n`** (thay thế màn hình hiện tại) vs **`/o`** (mở thêm cửa sổ mới).

## ✅ Câu hỏi tự kiểm tra (Self-Check Quiz)
1. Trong SAP Fiori, loại ứng dụng nào dùng để xem biểu đồ KPI theo thời gian thực từ SAP HANA?
2. Muốn mở giao dịch `MIRO` ở một cửa sổ mới mà không đóng màn hình `ME23N` đang mở, bạn gõ lệnh gì vào Command Field?

<details>
<summary>👉 Bấm để xem đáp án</summary>

1. **Analytical Apps** (Ứng dụng Phân tích).
2. Gõ **`/oMIRO`** (tiền tố `/o` mở session mới).
</details>
