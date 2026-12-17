# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:*Tạ Thành Long*
- **Lớp:*CNTT5*
- **Link repository:**
- **Hệ điều hành (Windows/macOS):*Windows*
- **Phiên bản Python (gõ `python --version`):*Python 3.12.2*

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_khach_tiem | O(n) | trường hợp xấu nhất không tìm thấy hoặc phần tử ở cuối , vòng lặp for duyệt qua toàn bộ n phần tử của ds_khach_tiem và mỗi lần kiểm tra mất O(1) |
| loc_trung | O(n^2) | vòng lặp for chạy n lần và ở mỗi lần lặp phép kiểm tra not in ket_qua trên list duyệt tuyến tính tối đa n phần tử khi tất cả mã đều khác nhau |
| goi_het | O(n^2) | vòng lặp while chạy n lần và mỗi lần gọids_cho.pop(0)trên list  ,dịch tất cả các phần tử sang bên trái tôns 
0(n)|
## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] huy_tiem
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi
Mà làm hàm lỗi `VXXV`


### b) Tên lỗi Python báo
text : 
IndexError: string index out of range


### b) Nguyên nhân

nếu chỉ kiểm tra  `len(ma) == 1`mà thiếu trường hợp chuỗi rỗng : (`len(ma) == 0`).Khi truyền một chuỗi đối xứng có độ dài chăn như `"VXXV"` hoặc `""`, các lời gọi đệ quy cắt dần hai đầu (`ma[1:-1]`) =>chuỗi rỗng, khiến biểu thức `ma[0] != ma[-1]` ngoài phạm vi truy cập => báo lỗi  `IndexError`
