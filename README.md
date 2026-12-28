# Lab F4 – Điều hướng đa màn hình trong Flutter (Danh bạ mini)

**Môn:** INT4211 – Lập trình trên các thiết bị di động
**Họ tên:** Nguyễn Thị Thanh Triều · **MSSV:** 231A310126 · **Lớp:** [VHU-261] LTDD
**Project:** `f4_danhba` · Flutter Material 3 · chỉ kèm `lib/` và `pubspec.yaml`

Ba màn hình chính: Danh sách (`ContactListPage`), Chi tiết (`ContactDetailPage` nhận `Contact` qua tham số constructor), Thêm/Sửa (`ContactEditPage`, `banDau == null` là thêm mới). Mở màn hình bằng `Navigator.push` + `MaterialPageRoute`, nhận kết quả bằng `await Navigator.push<DetailResult>(...)`, trả kết quả bằng `Navigator.pop(context, giaTri)`, xử lý đủ hai trường hợp `result == null` (bấm Back) và `!mounted`. Model `Contact` bất biến (`final` + `copyWith`), kết quả gói trong `DetailResult` + enum `DetailAction`. Màn hình Giới thiệu mở bằng named route `/about` (`pushNamed`). `PopScope(canPop: !_daSua, onPopInvokedWithResult: ...)` chặn thoát khi còn thay đổi chưa lưu và hiện hộp thoại "Bỏ thay đổi?".

Bài nâng cao: NC1 màn hình Tìm kiếm trả về liên hệ được chọn (`await Navigator.push<Contact>` rồi mở chi tiết); NC2 `Hero(tag: dienThoai)` cho avatar bay mượt từ Danh sách sang Chi tiết.

Báo cáo chi tiết: xem `BAO_CAO_F4.md`.
