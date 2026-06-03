Phần 1 - Phân tích logic chiến lược kiến trúc
    3 tiêu chí nghiệp vụ cốt lõi:
1. Khả năng mở rộng (Scalability)
    Session-based: Đòi hỏi Server phải duy trì một trạng thái dữ liệu (Stateful) 
trên RAM hoặc Centralized DB (như Redis) để đối chiếu Session ID. Khi lượng người dùng đồng thời (Concurrent Users) 
đạt mốc hàng triệu, chi phí đồng bộ hóa dữ liệu giữa các cụm Server (Session Replication) hoặc nghẽn băng thông tại 
tầng Cache DB sẽ trở thành một "cơn ác mộng" về hạ tầng.
    JWT: Hoạt động theo cơ chế Stateless (Không trạng thái). Bản thân Token đã tự chứa (Self-contained) mọi thông
tin nhận diện. Server chỉ cần dùng thuật toán mã hóa (như HS256/RS256) và Secret Key để xác minh tính toàn vẹn của 
Token mà không cần tốn bất kỳ một byte RAM nào để lưu trữ phiên làm việc-> Giúp hệ thống mở rộng theo chiều ngang 
(Horizontal Scaling) một cách vô hạn và dễ dàng.

2. Hoạt động trên Đa thiết bị (Cross-device / Cross-platform)
    Session-based: Dựa dẫm hoàn toàn vào cơ chế Cookie của trình duyệt Web. Khi chuyển sang ứng dụng Mobile 
(iOS/Android), việc quản lý Cookie trở nên cực kỳ phức tạp. Ngoài ra, việc gọi API từ các domain khác nhau rất 
dễ bị chặn bởi chính sách CORS.

    JWT: Tồn tại dưới dạng một chuỗi văn bản thuần túy (String). Cả ứng dụng Web (React/Vue) lẫn Mobile 
(Flutter/Native) đều có thể dễ dàng lưu trữ chuỗi này vào bộ nhớ cục bộ và đính kèm thủ công vào tiêu đề HTTP 
Request (Authorization: Bearer <token>) mà không gặp bất kỳ rào cản nào về nền tảng hay CORS. 

3. Tích hợp trong kiến trúc Microservices phân tán

    Session-based: Khi Service A muốn xác thực người dùng, nó phải thực hiện một cuộc gọi mạng (Network call)
sang Service Quản lý Session hoặc truy vấn trực tiếp vào DB dùng chung. Điều này tạo ra hiện tượng 
Single Point of Failure (nếu dịch vụ session chết, toàn bộ hệ thống sập) và làm tăng độ trễ (Latency) của API.

    JWT: Mang tính chất phi tập trung (Decentralized). Khi Gateway hoặc các Microservices nhận được JWT, 
chúng tự giải mã và kiểm tra chữ ký số một cách độc lập ngay tại local bộ nhớ của dịch vụ đó, giúp giảm thiểu 
tối đa các kết nối mạng không cần thiết trong hệ thống nội bộ.

-> JSON Web Token (JWT) là giải pháp bắt buộc và tối ưu nhất cho hệ thống 
Blockchain Explorer này.


Phần 2 - Thực thi: Báo cáo đánh giá chiến lược xác thực
Chủ đề: Đề xuất giải pháp xác thực cho hệ thống Blockchain Explorer toàn cầu.
1. Đánh giá chi tiết các phương án
    Phương án 1: Session-based Authentication (Stateful)
    Ưu điểm:Kiểm soát phiên tức thì (Immediate Revocation): Quản trị viên có thể hủy phiên đăng nhập, 
đăng xuất người dùng hoặc khóa tài khoản ngay lập tức bằng cách xóa dữ liệu Session trên Server.Bảo mật phía 
Client cao: Cookie (với cờ HttpOnly và Secure) có khả năng chống lại các cuộc tấn công đánh cắp mã độc như 
XSS (Cross-Site Scripting) rất tốt theo cơ chế tự động của trình duyệt.
    Nhược điểm:Nghẽn cổ chai tài nguyên (Scalability Bottleneck): Lưu trữ thông tin của hàng triệu người 
dùng sẽ tiêu tốn tài nguyên bộ nhớ cực lớn, làm tăng chi phí vận hành hạ tầng Server.Kém linh hoạt với 
Microservices: Bắt buộc các dịch vụ phải kết nối đồng bộ tới một kho lưu trữ Session tập trung, tạo ra độ 
trễ cao cho các tính năng thời gian thực (như gửi cảnh báo biến động ví).

    Phương án 2: JSON Web Token - JWT (Stateless)
    Ưu điểm:Khả năng mở rộng tối đa (High Scalability): Server hoàn toàn không lưu trạng thái phiên,
giảm tải 100% áp lực lưu trữ cho RAM, giúp hệ thống phục vụ hàng triệu người dùng truy cập cùng lúc một 
cách mượt mà.Tương thích hoàn hảo với Microservices và Đa nền tảng: Token được truyền tải dễ dàng qua
HTTP Header, cho phép các thiết bị Mobile, Web và các Microservices nội bộ tự xác thực độc lập, nhanh chóng
mà không cần truy vấn chéo lẫn nhau.
    Nhược điểm:Khó thu hồi Token lập tức: Một khi JWT đã được cấp ra, Server không thể thu hồi nó trước khi 
nó tự hết hạn (do Server không quản lý trạng thái).Nguy cơ lộ dữ liệu trong Payload: Phần Payload chỉ được 
mã hóa Base64Url (ai cũng đọc được), nếu lập trình viên sơ suất nhét các thông tin nhạy cảm của ví người 
dùng vào đây sẽ dẫn đến nguy cơ mất an toàn thông tin.

2. Kiến trúc đề xuất và Lý do lựa chọn

    Để đáp ứng trọn vẹn yêu cầu về hiệu suất cao của một Blockchain Explorer, đề xuất Triển khai kiến trúc 
xác thực bằng JWT kết hợp với các chiến lược kiểm soát rủi ro nâng cao:Cơ chế Dual-Token (Token kép): Cấp một cặp 
bao gồm Access Token (thời hạn ngắn, khoảng 15 phút để giảm thiểu rủi ro nếu bị lộ) và Refresh Token 
(thời hạn dài, lưu trữ an toàn trong Database để cấp lại Access Token mới mà không bắt người dùng đăng nhập lại).
Xác thực phi tập trung tại API Gateway: Sử dụng API Gateway làm đầu mối duy nhất nhận diện và kiểm tra chữ ký số 
của JWT từ Client gửi lên, sau đó đính kèm thông tin User đã xác thực vào Header nội bộ trước khi chuyển 
tiếp request xuống các Microservices bên dưới.Kết luận: JWT loại bỏ hoàn toàn các hạn chế về mặt hạ tầng của 
Session truyền thống, là "chìa khóa vàng" giúp Blockchain Explorer vận hành ổn định, có tốc độ phản hồi nhanh 
và sẵn sàng mở rộng quy mô toàn cầu.