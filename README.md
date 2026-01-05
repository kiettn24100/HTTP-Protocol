**HTTP Request**: (Yêu cầu)

Cấu trúc gồm 3 phần:
 
&nbsp; **Request Line**: `METHOD` + `URL` + `HTTP Version` (Ví dụ: `GET /index.html HTTP/1.1`)

&nbsp; **Headers**: Các thông tin bổ sung(meta-data)

&nbsp; **Body**: Dữ liệu gửi đi (thường dùng trong POST/PUT , còn GET thì thường không có body)

**HTTP Response**: (Phản hồi)

Cấu trúc gồm 3 phần:

&nbsp; **Status Line**: `HTTP Version` + `Status Code` + `Reason Phrase` (Ví dụ: `HTTP/1.1 200 OK`)

&nbsp; **Headers**: Thông tin về Server, Nội dung trả về

&nbsp; **Body**: Nội dung chính (HTML, JSON , ảnh...)

**HTTP Methods**: (Các phương thức)

Đây là các hành động mà Client muốn Server thực hiện.

- `GET`: Lấy tài nguyên. Tham số truyền trên URL

- `POST`: Gửi dữ liệu lên server để xử lý (ví dụ: Login , gửi biểu mẫu...). Dữ liệu gửi lên nằm trong phần Body

- `HEAD`: Giống GET nhưng chỉ trả về Header và không trả về Body (dùng để kiểm tra link sống hay chết)

- `PUT`: Tạo mới hoặc ghi đè toàn bộ nội dung tại URL được chỉ định 

- `DELETE`: Xóa tài nguyên tại URL được chỉ định

- `OPTIONS`: Hỏi Server xem phương thức nào được hỗ trợ tại URL đó

- `PATCH`: Cập nhật một phần tài nguyên , khác với PUT cập nhật toàn bộ

- `TRACE`: Yêu cầu Server gửi lại chính Request mà nó nhận được 

**URLs**: (Uniform Resource Locators)

Cấu trúc chuẩn: `protocol://hostname:port/path?query#fragment`

 - Protocol: `http` hoặc `https`

 - Hostname: Tền miền hoặc IP

 - Port: Cổng (Mặc định HTTP là 80, HTTPS là 443)

 - Path: Đường dẫn đến tài nguyên (`/admin/login.php`)

 - Query String: Tham số gửi đi, bắt đầu bằng `#` (Phần này không được gửi lên Server)

 - URL Encoding: Các ký tự đặc biệt được mã hóa (Ví dụ: dấu cách là `%20`, dấu `/` là `%2F`...)

**HTTP Headers** (Chi tiết Request & Response)

&nbsp; A. Request Headers (Client gửi đi)

- **Host**: Tên miền của server

- **User-Agent**: Thông tin về trình duyệt của Client

- **Referer**: Địa chỉ trang web trước đó dẫn tới trang hiện tại 

- **Cookie**: Gửi session ID hoặc token lên Server xác thực 

- **Accept**: Định dạng dữ liệu Client có thể hiểu (text/html, application/json...)

- **Content-Type**: Định dạng dữ liệu gửi trong body (Ví dụ: `application/x-www-form-urlencoded` hoặc `application/json`)

- **Authorization**: Chứa thông tin xác thực 

&nbsp; B. Response Headers (Server trả về)

- **Server**: THông tin phần mềm Server (Ví dụ: Apache/2.4, Nginx)

- **Set-Cookie**: Server yêu cầu trình duyệt lưu Cookie

- **Location**: Dùng trong chuyển hướng (Redirection 3xx), chỉ định URL mới

- **Content-Length**: Độ dài của body response

- **Cache-Control**: Chỉ thị việc lưu cache

**Cookies**:

Cookies giải quyết vấn đề "Stateless" của HTTP, dùng để duy trì phiên đăng nhập (Session)

- Cấu trúc: `Set-Cookie: name=value; attributes` 

- Các thuộc tính quan trọng (Flags):

Expires/Max-Age: Thời gian sống của cookie

Domain & Path: Phạm vi Cookie có hiệu lực 

Secure: Chỉ gửi Cookie qua kết nối HTTPS

HttpOnly: Ngăn chặn Javascript (document.cookie) truy cập cookie này -> Chống đánh cắp Cookie qua XSS

SameSite: Các options gồm: `Strict` , `Lax` , `None` . Kiểm soát việc gửi Cookie trong các request chéo trang (Cross-Site)

**Status Code** (Mã trạng thái):

- **1xx** (Informational): Thông tin (100 Continue)

- **2xx** (Success): Mã trạng thái báo request thành công

&nbsp; `200 OK`: Request thực hiện thành công 

&nbsp; `201 Created`: Tạo tài nguyên thành công 

- **3xx** (Redirection): Mã trạng thái báo chuyển hướng 

&nbsp; `301 Moved Permanently`: Chuyển hướng vĩnh viễn

&nbsp; `302 Found`: Chuyển hướng tạm thời

- **4xx** (Client Error): Mã trạng thái báo lỗi do phía Client

&nbsp; `400 Bad Request`: Request sai cú pháp 

&nbsp; `401 Unauthorized`: Chưa xác thực (chưa login)

&nbsp; `403 Forbidden`: Đã Login nhưng không có quyền truy cập

&nbsp; `404 Not Found`: Không tìm thấy tài nguyên 

&nbsp; `405 Method Not Allow`: Phương thức không được hỗ trợ (Ví dụ gửi POST vào trang chỉ nhận GET)

- **5xx** (Server Error): Lỗi do server

&nbsp; `500 Internal Server Error`: Lỗi code bên trong Server

&nbsp; `503 Service Unavailable`: Server quá tải hoặc bảo trì 

**HTTPS** (HTTP Secure): Bản chất là HTTP chạy trên **SSL/TLS** , nói nôm na là bản xịn hơn của HTTP , bảo mật hơn HTTP

Mục đích: 

- Mã hóa dữ liệu đườn truyền , ngăn chặn nghe lén

- Đảm bảo dữ liệu không bị sửa đổi trên đường đi

- Chứng minh Server là chính chủ

**HTTP Proxies**:

Proxy là gì? Là máy chủ trung gian giữa Client và Server

Burp Suite : là Proxy đặc biệt cho phép chặn Request gửi lên từ trình duyệt, có thể sửa đổi Request (tham số, headers, body) rồi mới gửi tới Server

**HTTP Authentication**:

Các cơ chế xác thực phổ biến trong giao thức HTTP:

&nbsp; **1. Basic Authentication**: Gửi username/password dạng `Base64(user:pass)` trong header. (Dễ bị giải mã nếu không dùng HTTPS)

&nbsp; **2. Token-Based (Bearer Token/JWT)**: Thường dùng cho API. Client gửi token trong header `Authorization: Bearer <token>`.




