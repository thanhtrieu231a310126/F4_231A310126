# Báo cáo Lab F4 – Điều hướng đa màn hình trong Flutter

**Môn:** INT4211 – Lập trình trên các thiết bị di động
**Họ tên:** Nguyễn Thị Thanh Triều · **MSSV:** 231A310126 · **Lớp:** [VHU-261] LTDD
**Repo:** https://github.com/thanhtrieu231a310126/F4_231A310126

## 1. Sản phẩm

App "Danh bạ mini" (`f4_danhba`, toàn bộ trong `lib/main.dart`, 442 dòng): Danh sách → Chi tiết → Thêm/Sửa, cộng màn hình Giới thiệu và Tìm kiếm. Truyền dữ liệu sang màn hình con bằng tham số constructor (`ContactDetailPage(contact: ...)`), nhận kết quả bằng `await Navigator.push<DetailResult>(...)` và `Navigator.pop(context, DetailResult(...))`. Model `Contact` bất biến (`final` + `copyWith`), kết quả trả về gói trong `DetailResult` với enum `DetailAction { updated, deleted }`. Hai dòng phòng thủ sau `await` đều có mặt: `if (result == null) return;` và `if (!mounted) return;` (ở Chi tiết dùng `context.mounted`). Màn hình Giới thiệu khai báo named route `/about` và mở bằng `pushNamed`. Màn hình Thêm/Sửa bọc `PopScope(canPop: !_daSua, onPopInvokedWithResult: ...)`; cờ `_daSua` bật qua `Form(onChanged: ...)`, bấm Back khi đã sửa sẽ hiện hộp thoại "Bỏ thay đổi?".

Chưa chạy app thật trên máy ảo/điện thoại và chưa chạy được `flutter analyze` (máy làm bài không có Flutter) nên chưa có ảnh màn hình và ảnh kết quả analyze; cột quan sát dưới đây là kết quả kỳ vọng suy ra từ phân tích code, cần đối chiếu khi chạy thật.

## 2. Bảng 7 kịch bản kiểm thử

| # | Thao tác | Kết quả đúng phải thấy | Quan sát |
|---|---|---|---|
| 1 | Bấm vào một liên hệ | Mở Chi tiết đúng người, AppBar có nút Back | Kỳ vọng: đúng, Contact truyền qua constructor, route nằm trên ngăn xếp nên AppBar tự có Back |
| 2 | Ở Chi tiết bấm Back | Về Danh sách, không hiện SnackBar (kết quả là null) | Kỳ vọng: đúng, pop không kèm giá trị nên result == null và hàm return sớm |
| 3 | Sửa liên hệ rồi bấm Lưu | Về Danh sách, dòng đó đã đổi, SnackBar "Đã cập nhật" | Kỳ vọng: đúng, DetailResult(updated, sua) trả về, setState thay phần tử tại vị trí cũ |
| 4 | Bấm Xóa ở Chi tiết | Liên hệ biến mất, SnackBar "Đã xóa" | Kỳ vọng: đúng, DetailResult(deleted) khiến danh sách removeAt(viTri) |
| 5 | Bấm nút + rồi Lưu khi để trống tên | Báo lỗi ngay dưới ô, không rời màn hình | Kỳ vọng: đúng, validator trả "Không được để trống", validate() false nên không pop |
| 6 | Nhập dở rồi bấm Back | Hộp thoại "Bỏ thay đổi?" hiện lên | Kỳ vọng: đúng, _daSua = true nên canPop = false, callback hiện AlertDialog |
| 7 | Bấm biểu tượng thông tin trên AppBar | Mở màn hình Giới thiệu bằng pushNamed | Kỳ vọng: đúng, route /about đã khai báo trong MaterialApp.routes |

## 3. Đối chiếu với Lab A5 (Android) và Lab A8 (Fragment)

| Việc cần làm | Android (Java) | Flutter (Dart) |
|---|---|---|
| Mở màn hình mới | new Intent(this, X.class) + startActivity | Navigator.push + MaterialPageRoute |
| Truyền một đối tượng | Lớp phải implements Parcelable | Truyền thẳng qua constructor |
| Nhận kết quả trả về | registerForActivityResult + launcher | final kq = await Navigator.push(...) |
| Trả kết quả đi | setResult(RESULT_OK, data) + finish() | Navigator.pop(context, giaTri) |
| Người dùng bấm Back | resultCode = RESULT_CANCELED | Giá trị trả về là null |
| Chặn thoát khi chưa lưu | onBackPressedDispatcher | PopScope(canPop: false, ...) |
| Khai báo màn hình | Bắt buộc trong AndroidManifest.xml | Không cần khai báo gì cả |
| Ngăn xếp màn hình | Back stack của Activity/Fragment (Lab A8: addToBackStack) | Route stack do Navigator quản lý |

Số dòng code cho cùng chức năng "mở chi tiết, sửa, trả kết quả về": bản Flutter nằm gọn trong một file 442 dòng cho cả 5 màn hình; riêng luồng mở chi tiết + chờ kết quả + cập nhật danh sách khoảng 30 dòng. Bên Android (Lab A5/A8) cùng luồng phải trải ra nhiều file: Activity/Fragment, layout XML riêng cho từng màn hình, khai báo Manifest, lớp model Parcelable, launcher đăng ký nhận kết quả — tổng số dòng và số file đều nhiều hơn rõ rệt. Ưu điểm thật sự của Flutter: truyền thẳng đối tượng có kiểm tra kiểu lúc biên dịch, không khóa chuỗi, không Parcelable, màn hình chỉ là widget nên dựng nhanh. Ưu điểm thật sự của Android: Activity là đơn vị được hệ điều hành quản lý nên mở được từ app khác, nhận deep link, chạy nền và xuất hiện trong Recents; route của Flutter chỉ tồn tại bên trong app. Với Fragment ở Lab A8, Android còn hiển thị được hai màn hình cùng lúc trên tablet (master–detail), điều Navigator mặc định không làm sẵn.

## 4. Câu hỏi phân tích

**1. Ở kịch bản 2, vì sao kết quả trả về là null? Tương đương giá trị nào bên Android?**
Bấm Back là pop không kèm giá trị, nên Future của `Navigator.push` hoàn thành với null. Bên Android tương đương `resultCode = RESULT_CANCELED` khi Activity con kết thúc mà không gọi setResult.

**2. Xóa dòng `if (!mounted) return;` rồi chạy flutter analyze, công cụ báo gì?**
Báo cảnh báo `use_build_context_synchronously`: dùng BuildContext sau một khoảng async gap mà chưa kiểm tra widget còn mounted hay không. Đây là cảnh báo, không phải lỗi biên dịch, nhưng bỏ qua có thể gây crash khi widget đã bị gỡ trong lúc chờ.

**3. Nếu Contact không dùng final mà cho sửa trực tiếp, chuyện gì xảy ra khi màn hình con đổi tên rồi bấm Back (không bấm Lưu)?**
Màn hình con sửa thẳng đối tượng mà danh sách đang giữ, nên dù bấm Back hủy bỏ, dữ liệu gốc đã bị đổi; lần vẽ lại tiếp theo danh sách sẽ hiện tên mới dù người dùng không hề lưu. Bất biến + copyWith tránh được điều này: bản sửa là đối tượng mới, chỉ thay vào danh sách khi kết quả trả về thật sự là updated.

## 5. Bài nâng cao

- NC1 Tìm kiếm: biểu tượng kính lúp trên AppBar mở `SearchPage` bằng `await Navigator.push<Contact>(...)`; gõ tên/số điện thoại lọc danh sách ngay khi gõ, bấm một kết quả thì `Navigator.pop(context, contact)` trả liên hệ về, Danh sách tìm vị trí và mở luôn Chi tiết. Bấm Back ở Tìm kiếm trả null và không làm gì thêm.
- NC2 Hero: avatar ở Danh sách và avatar lớn ở Chi tiết cùng bọc `Hero(tag: dienThoai)`, hệ thống tự tạo hiệu ứng bay mượt khi push/pop; số điện thoại dùng làm tag vì mỗi liên hệ một số riêng.

## 6. Câu hỏi ôn tập

**Navigator.push và Navigator.pop làm gì với ngăn xếp route?** push đặt route mới lên đỉnh ngăn xếp và hiển thị nó; pop gỡ route trên đỉnh, lộ màn hình bên dưới, có thể kèm giá trị trả về cho nơi đã push.

**Truyền dữ liệu sang màn hình mới trong Flutter bằng cách nào? So sánh với Intent.putExtra.** Bằng tham số constructor của widget màn hình, trình biên dịch kiểm tra kiểu ngay khi gõ. Intent.putExtra dùng khóa chuỗi và giá trị phải là kiểu nguyên thủy/Parcelable, sai khóa hay sai kiểu chỉ phát hiện lúc chạy.

**Vì sao phải kiểm tra null và mounted sau await?** null vì người dùng có thể bấm Back thay vì bấm nút trả kết quả; mounted vì trong lúc chờ, widget có thể đã bị gỡ khỏi cây, dùng context của nó sẽ gây lỗi.

**PopScope dùng để làm gì? Hai tham số chính phối hợp thế nào?** Chặn thao tác thoát khi còn thay đổi chưa lưu. `canPop: false` khiến hệ thống không tự pop mà gọi `onPopInvokedWithResult` với didPop = false; lúc đó tự hỏi người dùng rồi quyết định có pop hay không. Khi canPop = true thì thoát bình thường và callback chạy với didPop = true.

**Khi nào dùng pushReplacement thay cho push?** Khi màn hình hiện tại không cần quay lại nữa, ví dụ sau khi đăng nhập thành công chuyển vào trang chính; pushReplacement thay màn hình hiện tại trong ngăn xếp nên Back không quay về màn hình đăng nhập.
