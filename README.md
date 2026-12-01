# ONE & EMC BOOKING EDITOR V3 PRO – by Jay Cao

Phiên bản mã nguồn triển khai ban đầu (MVP), không phải bản production đã được xác nhận. React + Vite; xử lý PDF và OCR trong trình duyệt; không có backend hoặc tài khoản.

## Chạy trên máy
Node.js 22 LTS, npm, kết nối Internet để cài thư viện.

```bash
npm install
npm run test
npm run dev
npm run build
npm run preview
```
Mở URL Vite in ở terminal. Không mở index.html trực tiếp qua file://.

## Triển khai GitHub / Netlify
1. Giải nén ZIP, tạo repository `booking-editor-v3-pro`, đưa **nội dung thư mục dự án** lên nhánh `main` (không đưa file PDF/Excel thực tế, node_modules, dist hoặc backup có dữ liệu khách hàng).
2. Netlify → Add new project → Import an existing project → chọn repository. Build command `npm run build`; publish `dist`; Node 22. Đã có netlify.toml.
3. Sau khi build thành công, dùng PDF giả lập để kiểm tra trước khi dùng thật. Không thay thế site cũ cho tới khi kiểm thử hoàn tất. Không có triển khai thật trong lần bàn giao này.

## Dữ liệu Excel người dùng cung cấp
- Depot Management → Nhập Excel PICK UP → chọn `PICK UP ONE (2).xlsx`: đọc sheet DANH MỤC PICKUP, ánh xạ tên/địa chỉ/điện thoại. File có 7 dòng tên depot không trống.
- Chọn `PICK UP EMC (2).xlsx`: đọc sheet DANH MỤC DEPOT, ánh xạ tên/PIC/TELNO. File có 4 dòng tên depot không trống. Không suy đoán địa chỉ EMC.
- Templates → Nhập sửa bk.xlsx: đọc các cặp `.Text` / `.Replacement.Text` và một số lời gọi `ReplaceText` từ cột đầu; không chạy VBA. Mỗi sheet có cặp hợp lệ trở thành template riêng, carrier ban đầu Unknown. Kiểm tra tên, hãng và cặp thay thế trước khi dùng. Không nhập công thức VBA phức tạp hay các quy tắc vị trí. Excel không được đóng gói vào ZIP.

## Quy trình
Upload PDF → kiểm tra hãng, số booking → chọn template hoặc tạo quy tắc → tìm vùng text item → kiểm tra giá trị cũ/mới và xác nhận từng vùng → tạo preview → kiểm tra → tải INTERNAL COPY. Có thể tải PDF nguồn byte-for-byte; tên dựa trên booking number nếu biết. Bản nội bộ có hậu tố INTERNAL COPY trong tên file và nhãn trên mỗi trang; không phải xác nhận của hãng. Bản nguồn giữ nguyên cả dấu nhận diện vốn có. Không sử dụng bản nội bộ như chứng từ chính thức. Để bảo vệ bố cục, xuất bản nội bộ sẽ từ chối nếu không tìm được khoảng trống để gắn nhãn. PDF phủ chữ không phải redaction: chữ bên dưới vẫn có thể tìm thấy hoặc trích xuất. Không dùng để che dữ liệu nhạy cảm. Luôn đối chiếu lại preview với nguồn, chỉ dùng bản nội bộ cho mục đích kiểm tra.

Batch Processing: xác nhận từng file trước, sau đó xuất ZIP; bỏ qua file lỗi hoặc còn thay đổi chưa duyệt. OCR: tải mô hình ngôn ngữ lần đầu qua mạng, nhận dạng trên thiết bị; không gửi nội dung PDF ra ngoài. Settings: cấu hình tự lưu; lưu phiên PDF trong IndexedDB theo lựa chọn chủ động; backup JSON có thể chứa thông tin nội bộ, giữ riêng tư.

## Phạm vi thực tế
Có mã cho: Dashboard, PDF upload nhiều file, nhận diện hãng/booking cơ bản, PDF.js preview từng trang, tìm text, click chọn text item, rules literal/exact/whole word, phạm vi trang, template CRUD cơ bản, Excel import depot/template, depot CRUD, OCR trang/toàn bộ, text compare theo thứ tự item, history, undo/redo phiên hiện tại, ZIP, theme, lưu/khôi phục phiên, PWA app shell. Tên file và nhận diện hãng phải kiểm tra thủ công nếu dữ liệu không rõ.

Giới hạn: không hỗ trợ chỉnh sửa đáng tin cậy trên mọi PDF; scan chỉ OCR; không sửa PDF mã hóa, chữ/trang xoay, text chia thành nhiều item, layout phức tạp, font Unicode tùy chỉnh hoặc redaction thật. Font chuẩn Helvetica/Courier/TimesRoman thay cho font thương mại; không bảo đảm giống font gốc. Phần nền chữ phủ có thể không giống nền tài liệu; cần kiểm tra preview. Chưa triển khai đầy đủ trích xuất trường booking tự động, form nghiệp vụ theo hãng, regex do người dùng nhập, quản lý font nâng cao, thumbnails, xoay trang, OCR vùng và tiền xử lý ảnh nâng cao, overlay/difference trực quan, xuất riêng trang, backup/import đa định dạng, thiết lập nâng cao, xử lý batch tự động theo template, hoặc migration phức tạp. PWA chưa xác minh cài đặt trên iOS; mô hình OCR không được precache. Dữ liệu lịch sử/thiết lập không mã hóa trên máy. Để sử dụng chính thức cần kiểm thử bảo mật, cập nhật thư viện và đối chiếu tài liệu thực tế; SheetJS npm 0.18.5 là bản cũ, chỉ nhập Excel tin cậy và cần nâng cấp trước khi dùng sản xuất.

## Kiểm thử lúc bàn giao
- `npm run test`: 4 test logic chạy thành công (nhận diện, tên, rule tắt/trống/phạm vi, nhập cặp VBA, tên trùng, compare số trang).
- Kiểm tra cú pháp JSX qua TypeScript transpile: không lỗi cú pháp phát hiện.
- `npm install` không hoàn thành trong môi trường hiện tại vì registry không phản hồi; `npm run build` không chạy được vì thiếu Vite. Chưa có dist, chưa có lockfile, chưa xác minh chạy trên trình duyệt, OCR worker, PDF xuất, hay điện thoại. Không khẳng định các tính năng tích hợp đã hoạt động thực tế. Website tham khảo không truy cập được khi kiểm tra.
