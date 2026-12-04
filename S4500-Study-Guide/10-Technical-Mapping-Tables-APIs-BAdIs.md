# Unit 10 (Bonus): SAP MM Technical Mapping — Tables, APIs, BAdIs & Debug Guide
*(Cẩm nang Ánh xạ Nghiệp vụ MM ↔ Kỹ thuật SAP S/4HANA dành riêng cho Technical / ABAP / Integration Developer)*

> **Dành cho ai:** ABAP Developer, SAP BTP / Integration Developer, Fiori Developer hoặc Technical Architect muốn **đọc hiểu Functional Spec (FS) trong 5 phút**, viết truy vấn đúng bảng S/4HANA, gọi BAPI/OData API không dính lỗi ngầm, và debug lỗi MM ↔ FI nhanh gọn.

![Bản đồ Kỹ thuật SAP S/4HANA MM: Tables, Foreign Keys, APIs, BAdIs](./images/10-technical-er-api-map.png)

---

## Phần 1: S/4HANA Simplification — Những Thay đổi Bắt buộc Biết (ECC vs S/4HANA)

Nếu bạn đọc code cũ hoặc tài liệu SAP ECC trên mạng, rất dễ bị "sập bẫy" các bảng đã bị thay thế trong S/4HANA:

| Hạng mục | SAP ECC (Cũ) | SAP S/4HANA (Mới) | Lưu ý sống còn cho Developer |
| :--- | :--- | :--- | :--- |
| **Chứng từ Kho (GR/GI)** | `MKPF` + `MSEG` | **`MATDOC`** | `MKPF`/`MSEG` vẫn đọc được qua Compatibility Views, nhưng **luôn `SELECT` từ `MATDOC`** (hoặc CDS View `I_MaterialDocumentItem_2`) để tối ưu tốc độ HANA! |
| **Điều kiện Giá (Pricing)** | `KONV` | **`PRCD_ELEMENTS`** | Nối `EKKO-KNUMV = PRCD_ELEMENTS-KNUMV` và `EKPO-EBELP = PRCD_ELEMENTS-KPOSN`. Bảng `KONV` không còn lưu dữ liệu mới! |
| **Sổ cái Kế toán (FI)** | `BSEG`, `BSIK`, `BSAK`, `FAGLFLEXA` | **`ACDOCA`** *(Universal Journal)* | Bảng đơn ghi cả FI + CO + Asset + ML. Bảng `BKPF` vẫn là Header. |
| **Mã Vật tư (`MATNR`)** | `CHAR 18` | **`CHAR 40`** *(Field Length Extension)* | Kiểm tra kỹ interface/RFC/IDoc ra hệ thống ngoài nếu còn cắt chuỗi 18 ký tự! |
| **Nhà cung cấp (Vendor)** | `XK01/MK01/FK01` (`LFA1`) | **`BP`** (`BUT000` + `CVI_VEND_LINK` → `LFA1/LFB1/LFM1`) | Khi tạo NCC bằng API, dùng **`API_BUSINESS_PARTNER`** hoặc `CL_MD_BP_MAINTAIN`, không gọi BDC `XK01`! |
| **Output Management** | `NAST` | **BRF+ (APOC)** *(nhưng MM vẫn hỗ trợ song song `NAST`)* | Kiểm tra xem dự án đang bật *BRF+ Output Management* hay *Classic NAST* trước khi custom Form in PO! |

---

## Phần 2: Bản đồ Bảng dữ liệu & Khóa nối (Join Keys) xuyên suốt Chu trình P2P

### 1. Các bảng & trường (Fields) hay dùng nhất trong FS
- **PR (`EBAN` / `EBKN`):**
  - `BANFN` (Số PR), `BNFPO` (Số dòng), `MATNR`, `WERKS`, `MENGE`, `PREIS`, `KNTTP` (Account Assignment Cat: `K/A/P`), `PSTYP` (Item Cat: `0` Standard, `3` Subcontracting, `7` STO), `EBELN` (PO đã tạo từ PR này), `LOEKZ` (Deletion Indicator = `'X'` nếu đã xóa!).
- **PO (`EKKO` / `EKPO` / `EKET` / `EKKN` / `EKBE`):**
  - `EKKO`: `EBELN` (Số PO), `BUKRS`, `BSTYP` (`'F'` = PO, `'K'` = Contract, `'L'` = Scheduling Agreement), `BSART` (Doc Type: `NB`, `UB`...), `LIFNR`, `EKORG`, `EKGRP`, `WAERS`, `KNUMV` *(khóa nối Pricing)*, `FRGKE` (Release Indicator).
  - `EKPO`: `EBELN`, `EBELP`, `LOEKZ` *(⚠️ luôn lọc `LOEKZ = ''` để tránh lấy dòng đã xóa!)*, `MATNR`, `TXZ01` (Short Text), `MENGE`, `NETPR`, `PEINH` (Price Unit — **cực dễ dính bug tính sai tổng tiền nếu quên chia `PEINH`!**), `WEBRE` (GR-Based IV), `WEPOS` (GR Indicator), `REPOS` (IR Indicator), `ELIKZ` (Delivery Completed), `EREKZ` (Final Invoice).
  - **`EKBE` (PO History — Bảng vàng khi viết Report đối soát PO–GR–IR!):**
    - `VGABE = '1'` → Goods Receipt (`BELNR` = số `MBLNR` trên `MATDOC`)
    - `VGABE = '2'` → Invoice Receipt (`BELNR` = số `BELNR` trên `RBKP`)
    - `SHKZG = 'S'` (Debit / Nhập `+`), `SHKZG = 'H'` (Credit / Hủy hoặc Trả hàng `-`).
- **Goods Receipt (`MATDOC`):**
  - `MBLNR`, `MJAHR`, `ZEILE`, `BWART` (`101`, `102`, `122`...), `EBELN`, `EBELP`, `LIFNR`, `MENGE`, `DMBTR`, `CANCELLED` (đã bị hủy chưa), `RECORD_TYPE = 'MDOC'`.
- **Invoice Verification (`RBKP` / `RSEG` / `RBCO`):**
  - `RBKP`: `BELNR`, `GJAHR`, `BLDAT`, `BUDAT`, `XBLNR` (Số hóa đơn NCC — Reference), `LIFNR`, `RMWWR` (Tổng tiền gồm thuế), `WMWST1` (Tiền thuế), `RBSTAT` (`'5'` = Posted, `'A'` = Parked, `'2'` = Deleted), `SPGRG/SPGRP/SPGRM` (Các cờ Block thanh toán).
  - `RSEG`: `BELNR`, `GJAHR`, `BUZEI`, `EBELN`, `EBELP`, `LFBNR` *(Số chứng từ GR gốc khi bật GR-Based IV!)*, `LFGJA`, `LFPOS`, `WRBTR` (Tiền trước thuế), `MENGE`, `MWSKZ` (Tax Code).

### 💡 Ví dụ cụ thể (ABAP SQL Truy vết trọn vòng đời PO `4500000201` của Việt Tech)
> **Bài toán thực tế:** Business yêu cầu viết Report đối soát cho `PO 4500000201`: *Đặt bao nhiêu → Đã nhập kho (GR) bao nhiêu → Đã lên hóa đơn (MIRO) bao nhiêu → Số chứng từ FI (`ACDOCA`) tương ứng là gì?*

```abap
" 1. Lấy thông tin PO + Tổng SL đã GR & IR ròng từ EKBE
SELECT a~ebeln, b~ebelp, a~lifnr, b~matnr, b~menge AS po_qty,
       b~netpr, b~peinh,
       SUM( CASE WHEN c~vgabe = '1' AND c~shkzg = 'S' THEN  c~menge
                 WHEN c~vgabe = '1' AND c~shkzg = 'H' THEN -c~menge
                 ELSE 0 END ) AS gr_net_qty,
       SUM( CASE WHEN c~vgabe = '2' AND c~shkzg = 'S' THEN  c~menge
                 WHEN c~vgabe = '2' AND c~shkzg = 'H' THEN -c~menge
                 ELSE 0 END ) AS ir_net_qty
  FROM ekko AS a
  INNER JOIN ekpo AS b ON a~ebeln = b~ebeln
  LEFT OUTER JOIN ekbe AS c ON b~ebeln = c~ebeln AND b~ebelp = c~ebelp
  WHERE a~ebeln = '4500000201'
    AND b~loekz = '' " Bỏ dòng đã xóa!
  GROUP BY a~ebeln, b~ebelp, a~lifnr, b~matnr, b~menge, b~netpr, b~peinh
  INTO TABLE @DATA(lt_po_status).

" 2. Nối từ Hóa đơn MIRO (RBKP) sang Chứng từ Kế toán FI (BKPF -> ACDOCA)
DATA(lv_awkey) = |{ ls_rbkp-belnr }{ ls_rbkp-gjahr }|. " VD: '51056001202026'

SELECT f~belnr AS fi_doc, f~gjahr, a~racct AS gl_account,
       a~ktosl AS obyc_key, a~hsl AS amount_local, a~drcrk AS dr_cr
  FROM bkpf AS f
  INNER JOIN acdoca AS a
    ON f~bukrs = a~rbukrs AND f~belnr = a~belnr AND f~gjahr = a~gjahr
  WHERE f~awtyp = 'RMRP'      " 'RMRP' = MIRO Invoice | 'MKPF' = MIGO GR
    AND f~awkey = @lv_awkey
    AND a~rldnr = '0L'        " Sổ cái chính (Leading Ledger)
  INTO TABLE @DATA(lt_fi_entries).
```

---

## Phần 3: Bản đồ BAPI, OData API, CDS Views, BAdIs & IDocs Chuẩn

| Nghiệp vụ | Classic BAPI (ABAP / RFC) | S/4HANA OData API (BTP / REST) | CDS View chuẩn (Clean Core) | BAdI hay custom nhất | IDoc Message Type |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tạo / Sửa PR** | `BAPI_PR_CREATE`<br>`BAPI_PR_CHANGE` | `API_PURCHASEREQ_PROCESS_SRV` | `I_PurchaseRequisitionAPI01` | `ME_PROCESS_REQ_CUST` | `PREQCR1` |
| **Tạo / Sửa PO** | `BAPI_PO_CREATE1`<br>`BAPI_PO_CHANGE` | `API_PURCHASEORDER_PROCESS_SRV` | `I_PurchaseOrderAPI01` | `ME_PROCESS_PO_CUST` *(validate / auto-fill field trên ME21N)* | `ORDERS` *(gửi NCC)*<br>`PORDCR1` *(nhận tạo PO)* |
| **Hợp đồng khung** | `BAPI_CONTRACT_CREATE` | `API_PURCHASECONTRACT_PROCESS_SRV` | `I_PurchaseContractAPI01` | `ME_PROCESS_PO_CUST` | `BLAORD` |
| **Nhập / Xuất kho (GR/GI)** | `BAPI_GOODSMVT_CREATE`<br>`BAPI_GOODSMVT_CANCEL` | `API_MATERIAL_DOCUMENT_SRV` | `I_MaterialDocumentHeader_2`<br>`I_MaterialDocumentItem_2` | `MB_MIGO_BADI` *(UI/Check)*<br>`MB_DOCUMENT_BADI` *(sau khi post)* | `MBGMCR` / `WMMBXY` |
| **Hóa đơn (MIRO)** | `BAPI_INCOMINGINVOICE_CREATE`<br>`BAPI_INCOMINGINVOICE_PARK` | `API_SUPPLIERINVOICE_PROCESS_SRV` | `I_SupplierInvoiceAPI01` | `INVOICE_UPDATE` *(lúc Save)*<br>`MRM_HEADER_CHECK` *(Validate)* | `INVOIC` *(nhận hóa đơn EDI)* |
| **Dịch vụ (SES)** | `BAPI_ENTRYSHEET_CREATE` *(Classic)* | `API_SERVICE_ENTRY_SHEET_SRV` *(Lean)* | `I_ServiceEntrySheetAPI01` | `MM_PUR_S4_SES_CHECK` | — |

### 💡 Ví dụ cụ thể (Bài toán Tích hợp e-Invoice / OCR đẩy hóa đơn vào `MIRO`)
> **Tình huống tại Công ty Việt Tech:** Công ty triển khai hệ thống đọc Hóa đơn điện tử (XML/OCR) bên ngoài (trên SAP BTP / Node.js) tự động đẩy hóa đơn vào SAP S/4HANA thay kế toán gõ tay `MIRO`.
> - **Luồng gọi API chuẩn:**
>   1. Hệ thống OCR đọc file XML của *Pin Minh Phát* → lấy được: Số hóa đơn `HD-000456`, Số PO `4500000201`, Số tiền chưa thuế `10.000.000`, VAT 10% `1.000.000`, Tổng `11.000.000`.
>   2. Gọi `GET` vào **`API_PURCHASEORDER_PROCESS_SRV`** (hoặc đọc `EKBE`/`MATDOC`) để kiểm tra PO `4500000201` đã có **Goods Receipt (`5000000310`)** hay chưa (vì NCC này bật `GR-Based IV`).
>   3. Gọi `POST` vào **`API_SUPPLIERINVOICE_PROCESS_SRV/A_SupplierInvoice`** (hoặc ABAP gọi `BAPI_INCOMINGINVOICE_CREATE`) truyền đầy đủ:
>      - `InvoiceIsGoodsReceiptBased = 'X'` → **Bắt buộc truyền kèm** `ReferenceDocument = '5000000310'` (`LFBNR`), `ReferenceDocumentFiscalYear = '2026'`, `ReferenceDocumentItem = '0001'`!
>      - `InvoiceGrossAmount = 11000000`, `TaxIsCalculatedAutomatically = 'X'`, `TaxCode = 'V1'`.
>   4. Nếu khớp 3 bên → SAP trả về `SupplierInvoice = '5105600120'`. Nếu lệch giá/SL hoặc chưa GR → gọi **`BAPI_INCOMINGINVOICE_PARK`** để lưu nháp (`RBSTAT = 'A'`) gửi Kế toán kiểm tra thủ công!

---

## Phần 4: Hiểu nhanh `OBYC` (MM ↔ FI) để Debug Lỗi trong 30 giây

Khi gọi `BAPI_GOODSMVT_CREATE` (`MIGO`) hoặc `BAPI_INCOMINGINVOICE_CREATE` (`MIRO`), lỗi phổ biến nhất dân Technical hay gặp là:
> **`M8 147` / `F5 ...`: *"Account determination for entry INT BSX 0001 ___ 3000 not possible"***

Cách đọc thông báo lỗi này trong **5 giây** (từ trái sang phải theo cấu trúc bảng **`T030`**):
1. `INT` = **Chart of Accounts** (Hệ thống tài khoản của Company Code `1010`).
2. `BSX` = **Transaction Key** (Khoản mục kế toán: `BSX` = Tồn kho, `WRX` = GR/IR, `PRD` = Chênh giá, `GBB` = Chi phí xuất kho, `VST` = Thuế đầu vào).
3. `0001` = **Valuation Grouping Code** (nhóm Plant/Company Code).
4. `___` = **Account Modifier** (chỉ dùng cho `GBB` như `VBR` xuất tiêu dùng, `VBO` gia công; với `BSX`/`WRX` thì để trống).
5. `3000` = **Valuation Class** lấy từ `MBEW-BKLAS` (tab *Accounting 1* trên Material Master).

👉 **Kết luận cho Technical:** Đây **100% là lỗi thiếu cấu hình bên Functional (FI/MM)** trong `OBYC` (hoặc Material Master chọn sai `Valuation Class`), **không phải bug code** — chụp đúng mã chuỗi `INT BSX 0001 ___ 3000` gửi Functional là họ fix xong trong 1 phút!

---

## Phần 5: Top 8 Lỗi Kinh điển khi Code BAPI / API trong SAP MM & Cách Fix

| # | Lỗi kinh điển | Nguyên nhân gốc rễ (Process + Tech) | Cách xử lý chuẩn |
| :-: | :--- | :--- | :--- |
| **1** | Gọi `BAPI_PO_CREATE1` / `BAPI_GOODSMVT_CREATE` thành công (không có lỗi trong `RETURN`), nhưng **vào `ME23N`/`MIGO` không thấy chứng từ!** | Quên gọi `BAPI_TRANSACTION_COMMIT` (hoặc gọi nhưng thiếu `WAIT = 'X'` làm bước sau chạy quá nhanh chưa kịp ghi DB!). | Luôn gọi `CALL FUNCTION 'BAPI_TRANSACTION_COMMIT' EXPORTING wait = 'X'.` khi `RETURN` không có type `'E'` / `'A'`. |
| **2** | Gọi `BAPI_PO_CHANGE` nhưng **sửa giá / số lượng không ăn** | Quên tick `'X'` vào bảng cờ tương ứng (`POITEMX`, `POHEADERX`, `POACCOUNTX`)! | Mọi trường thay đổi trong `POITEM` bắt buộc phải đánh `'X'` ở trường trùng tên trong `POITEMX` (và truyền đúng `PO_ITEM`). |
| **3** | Gọi `BAPI_GOODSMVT_CREATE` báo lỗi **Movement Type không hợp lệ** | Truyền sai `GOODSMVT_CODE`! Mỗi nghiệp vụ có 1 mã `GM_CODE` riêng. | Nhớ thuộc lòng: **`01`** = GR cho PO (`101`), **`03`** = Goods Issue (`201/261`), **`04`** = Transfer Posting (`311/301`). Ngoài ra với GR theo PO phải truyền **`MVT_IND = 'B'`**! |
| **4** | Gọi `BAPI_INCOMINGINVOICE_CREATE` bị báo **Balance is not zero** | Lệch giữa `GROSS_AMOUNT` (Header) với tổng `ITEM_AMOUNT` + thuế VAT, hoặc quên bật tự tính thuế. | Truyền `CALC_TAX_IND = 'X'` ở `HEADERDATA` + `TAX_CODE` ở từng dòng `ITEMDATA` (hoặc truyền tay chi tiết bảng `TAXDATA`). |
| **5** | Gọi `BAPI_INCOMINGINVOICE_CREATE` báo **GR-Based IV required** | PO bật cờ `EKPO-WEBRE = 'X'` nhưng khi tạo Invoice chỉ truyền `PO_NUMBER` mà quên truyền chứng từ GR gốc! | Đọc `EKBE` (`VGABE = '1'`) để điền đủ 3 trường: **`REF_DOC`** (số GR), **`REF_DOC_YEAR`**, **`REF_DOC_IT`** trên `ITEMDATA`. |
| **6** | Query bảng hoặc gọi BAPI báo **Material / Vendor / PO does not exist** dù dữ liệu rõ ràng có | Thiếu **Leading Zeros (số 0 ở đầu)** — VD truyền `'100001'` thay vì `'0000100001'`. | Luôn dùng hàm chuyển đổi `CONVERSION_EXIT_ALPHA_INPUT` (hoặc ABAP hiện đại: `|{ lv_lifnr ALPHA = IN }|`, và `CONVERSION_EXIT_MATN1_INPUT` cho `MATNR`). |
| **7** | Báo cáo tổng tiền PO bị **sai lệch 10x / 100x / 1000x** | Quên chia **`EKPO-PEINH` (Price Unit)**! VD: Giá `500.000 VNĐ` cho **`1.000 cái`** (`PEINH = 1000`), nếu lấy `MENGE * NETPR` sẽ nhân vống lên 1.000 lần! | Công thức chuẩn: `Net Value = ( MENGE / PEINH ) * NETPR` (hoặc lấy trực tiếp **`EKPO-NETWR`** cho tiền ròng đã tính sẵn!). |
| **8** | Gọi liên tiếp `BAPI_PO_CREATE1` → `BAPI_GOODSMVT_CREATE` bị lỗi **PO đang bị Lock** | PO vừa tạo xong chưa kịp nhả Lock (`ENQUEUE`) hoặc PO đang ở trạng thái **chưa được Approve** (`EKKO-FRGKE` chưa release). | Dùng `WAIT = 'X'` khi commit; kiểm tra trạng thái Release trên `EKKO-FRGKE` / `PROCSTAT` trước khi chạy GR. |

---

## Phần 6: 4 Special Processes Nhìn Dưới Góc Độ Technical

1. **STO — Stock Transport Order (`EKPO-PSTYP = '7'` / `EKKO-BSART = 'UB'` hoặc `'NB'`):**
   - Khác PO thường: không nhập Vendor bên ngoài mà nhập **Supplying Plant** (`EKKO-RESWK`).
   - Nếu chạy qua Delivery (tích hợp SD): từ STO sinh **Outbound Delivery (`LIKP`/`LIPS` — `VL10B`)** → Post Goods Issue (`VL02N`, MvT `641` hàng đang đi đường *Stock in Transit*) → Plant nhận chạy `MIGO` (`101`) tham chiếu Outbound Delivery!
2. **Subcontracting — Gia công (`EKPO-PSTYP = '3'`):**
   - Thành phần nguyên liệu gửi gia công (BOM) gắn trên PO lưu ở bảng **`RESB`** (nối qua `EKPO-EBELN` / `EBELP`).
   - Tồn kho gửi tại xưởng NCC lưu ở bảng **`MSLB`** (Special Stock `O`).
   - Khi chạy `BAPI_GOODSMVT_CREATE` nhận thành phẩm (`101`), nhớ truyền các dòng con tiêu hao NVL (`543`) với cờ `LINE_ID` và `PARENT_ID`!
3. **Pricing Conditions (`PRCD_ELEMENTS`):**
   - Trong Form in PO (Adobe Form / Smartform), không bao giờ chỉ lấy mỗi `EKPO-NETPR` nếu doanh nghiệp có chiết khấu, phí vận chuyển, thuế!
   - Nối `EKKO-KNUMV = PRCD_ELEMENTS-KNUMV` và `EKPO-EBELP = PRCD_ELEMENTS-KPOSN`, lọc theo `KSCHL` (Condition Type: VD `PB00`/`PBXX` giá gốc, `RA01` chiết khấu %, `FRA1` phí vận chuyển) và `KINAK = ''` *(chỉ lấy điều kiện giá đang active!)*.
4. **Output Management (In ấn / Gửi Email / IDoc):**
   - **Classic (`NAST`):** Bảng `NAST` (`KAPPL = 'EF'` cho PO, `OBJKY = EBELN`), xem cấu hình tại `NACE`.
   - **S/4HANA BRF+ (`APOC`):** Cấu hình rule tại T-Code **`OPD`** (*Output Parameter Determination*), kiểm tra log gửi tại bảng `APOC_D_OR_ITEM` hoặc tab *Output* trên Fiori *Manage Purchase Orders*.

---

## 📝 Checklist Ôn nhanh cho Technical Developer
- [x] Thuộc 5 bảng vàng S/4HANA: **`EKKO/EKPO`** (PO), **`EKBE`** (PO History), **`MATDOC`** (Kho), **`RBKP/RSEG`** (Hóa đơn MIRO), **`ACDOCA`** (Sổ cái FI).
- [x] Không quên **`LOEKZ = ''`**, **`PEINH`**, **`ALPHA = IN`**, và **`BAPI_TRANSACTION_COMMIT (WAIT = 'X')`**.
- [x] Hiểu nối `BKPF-AWTYP = 'MKPF'` (GR) và `'RMRP'` (MIRO) để truy vết bút toán FI trong `ACDOCA`.
- [x] Đọc được lỗi `OBYC` (`BSX`, `WRX`, `PRD`, `VST`) trong 5 giây để phân định rạch ròi lỗi Config vs lỗi Code!
