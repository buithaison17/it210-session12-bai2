Trong Spring Boot, khi thêm các thư viện thuộc hệ sinh thái Spring thì thường không cần khai báo version vì Spring Boot
đã có cơ chế quản lý version sẵn gọi là “Dependency Management”.

Cụ thể:

- Spring Boot sử dụng **BOM (Bill of Materials)** để quản lý toàn bộ phiên bản các thư viện tương thích với nhau.
- Khi mình dùng `spring-boot-starter-parent` hoặc `spring-boot-dependencies`, nó đã định nghĩa sẵn version cho từng thư
  viện Spring.
- Vì vậy, khi mình chỉ khai báo dependency (ví dụ spring-boot-starter-web), Maven/Gradle sẽ tự động lấy đúng version phù
  hợp.

Kết luận:
Không cần ghi version vì Spring Boot đã lo việc đồng bộ và quản lý version giúp mình, tránh xung đột thư viện và đảm bảo
tính tương thích.
