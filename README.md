# Xưởng PDF

Bộ công cụ PDF dùng nội bộ cho team. Mọi thao tác chạy ngay trong trình duyệt: file không được gửi lên máy chủ nào.

## Công cụ

- **Gộp PDF**: ghép nhiều file theo thứ tự tùy chọn.
- **Sắp xếp, xoay, xóa trang**: kéo thả thẻ trang.
- **Tách PDF**: lấy trang hoặc khoảng trang (ví dụ `1-3, 5, 8-`) thành file riêng hoặc gộp lại.
- **Chỉnh sửa và ký tên**: trình soạn thảo toàn màn hình
  - Sửa chữ có sẵn (bấm vào chữ để sửa), thêm chữ có định dạng (phông, cỡ, đậm, nghiêng, gạch chân, màu, nền, canh lề)
  - Chèn ảnh, con dấu, chữ ký vẽ tay
  - Vẽ tay, hình chữ nhật, elip, đường thẳng, mũi tên, tô sáng, hộp che
  - Hoàn tác, làm lại, sắp lớp trước/sau, phóng to/thu nhỏ, ảnh thu nhỏ các trang
- **Tách chữ ký**: xóa nền giấy khỏi ảnh chụp hoặc bản scan chữ ký (kể cả ảnh chụp sáng tối không đều), khoanh vùng, chọn màu mực, xuất PNG trong suốt. Chữ ký được lưu trong trình duyệt để dùng ngay ở nút Chữ ký của trình chỉnh sửa.
- **Tách mộc đỏ**: lấy riêng con dấu màu đỏ khỏi ảnh hoặc PDF, bỏ nền giấy, chữ đen và chữ ký xanh đè lên; xuất PNG trong suốt và lưu để đóng mộc trong trình chỉnh sửa.
- **Đóng dấu chìm**: chữ mờ trên mọi trang, có xem trước.
- **Đánh số trang**: chọn kiểu ghi, vị trí, bỏ qua trang bìa.
- **PDF sang JPG** và **Ảnh sang PDF**.
- **Nén PDF**: chụp lại trang thành ảnh để giảm dung lượng (chữ sau khi nén không chọn được).

## Chạy

Không cần cài đặt hay build. Mở `index.html` bằng trình duyệt, hoặc đặt lên bất kỳ máy chủ web tĩnh nào (GitHub Pages, máy chủ nội bộ…).

Trang tải thư viện từ cdnjs: pdf-lib 1.17.1, pdf.js 3.11.174, JSZip 3.10.1, và phông chữ từ Google Fonts. Máy dùng cần có Internet để tải các thư viện này.

Mỗi công cụ có đường dẫn riêng, ví dụ `index.html#gop`, `#tach`, `#chinh-sua`.

## Giới hạn

- File có mật khẩu chưa mở được.
- Chữ thêm mới hoặc chữ đã sửa được lưu vào PDF dưới dạng ảnh nét cao; phông chữ có thể khác phông gốc.
- File scan không có chữ để sửa trực tiếp: dùng Hộp che rồi Thêm chữ.
