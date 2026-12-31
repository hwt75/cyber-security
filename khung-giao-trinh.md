# Khung giáo trình AppSec 26 tuần

Mỗi tuần 5 buổi, mỗi buổi 4 giờ. Số tuần là ước lượng và được xem lại sau hai bài kiểm tra giữa kỳ (tuần 10 và 14).

**Đã chỉnh sau bài kiểm tra đầu vào (30/12/2026):**

- Thêm 2 tuần nền tảng, từ 24 lên 26 tuần. Mạng được dạy trong 2 tuần, và có thêm một tuần học khái niệm bảo mật web trước khi tập tấn công.
- Bài học chính viết bằng tiếng Việt, đủ để học mà không cần đọc nguồn tiếng Anh. Mỗi tuần có bảng thuật ngữ, vì công việc AppSec vẫn cần đọc tài liệu tiếng Anh.
- Ví dụ code dùng Java Spring Boot và Node.js.
- Lab chạy trong container Ubuntu trên Docker Desktop (Windows 11, 16 GB RAM), không cài Ubuntu vào Windows.
- Chưa cần mua gì ngoài TryHackMe Premium. Việc mua công cụ hoặc thi chứng chỉ được xem xét sau kiểm tra giữa kỳ 2.

## Môi trường lab

Container `lab` tạo ở [tuần 1](giao-trinh/tuan-01.md) dùng được cho hầu hết khóa học. Các phần cần làm khác:

| Tuần | Vấn đề | Cách làm |
|---|---|---|
| 2 | Wireshark cần giao diện đồ họa | Bắt gói bằng `tcpdump -w` trong lab, chép ra bằng `docker cp`, mở bằng Wireshark trên Windows |
| 3 | Container không có systemd, nên `systemctl` không chạy | Bật SSH bằng `service ssh start`. Phần systemd học qua máy ảo của TryHackMe |
| 4 trở đi | Burp Suite cần giao diện đồ họa; Juice Shop là container riêng | Cài Burp trên Windows. Juice Shop chỉ công bố cổng ở `127.0.0.1` |
| 20 | Build image và chạy Kubernetes | Chạy từ Windows bằng Docker Desktop, không chạy bên trong `lab` |

## Giai đoạn 1: Nền tảng và bảo mật web (tuần 1–14)

| Tuần | Nội dung | Lab và nguồn chính | Sản phẩm |
|---|---|---|---|
| 1 | Địa chỉ IP, subnet, TCP/UDP, cổng, DNS | [Bài học tuần 1](giao-trinh/tuan-01.md); TryHackMe Pre Security | Phiếu chẩn đoán lỗi kết nối |
| 2 | HTTP, TLS, reverse proxy, tường lửa, Nmap | TryHackMe Pre Security; Wireshark | Phân tích một phiên HTTPS bằng Wireshark |
| 3 | Linux: quyền file, SUID, tiến trình, xử lý log, SSH | OverTheWire Bandit | Script Bash phân tích log truy cập |
| 4 | Dựng lab; authentication và authorization, cookie, session, băm mật khẩu | Juice Shop chạy bằng Docker; Burp Suite Community | Module đăng nhập an toàn bằng Node.js hoặc Spring Boot |
| 5 | Same-origin policy; dữ liệu đầu vào không đáng tin: tham số hóa SQL, mass assignment; khái niệm cốt lõi (CIA, defense in depth, zero trust, ATT&CK) | OWASP Top 10:2025 | Bảng nối 10 nhóm lỗi với code bạn từng viết |
| 6 | Access control, authentication | PortSwigger; TryHackMe Web Application Pentesting (bắt đầu) | Tái hiện và vá một lỗi IDOR |
| 7 | SQL, NoSQL, command injection | PortSwigger | Vá injection, kèm test tự động |
| 8 | XSS, CSRF, CORS, clickjacking | PortSwigger | Cấu hình CSP cho một app nhỏ |
| 9 | SSRF, path traversal, file upload, XXE | PortSwigger | Module upload an toàn |
| 10 | **Kiểm tra giữa kỳ 1** | Juice Shop | Báo cáo 5 lỗi, có mức độ và cách vá |
| 11 | Bảo mật API: OWASP API Top 10 2023, GraphQL | PortSwigger API testing | Checklist kiểm thử API |
| 12 | Mật mã ứng dụng, băm mật khẩu, JWT, OAuth | PortSwigger | Review luồng đăng nhập một app |
| 13 | Business logic, race condition, deserialization, SSTI, prototype pollution | PortSwigger | Tái hiện và vá một race condition |
| 14 | **Kiểm tra giữa kỳ 2** | Ứng dụng do Claude giao | Báo cáo pentest hoàn chỉnh |

## Giai đoạn 2: Kỹ năng AppSec (tuần 15–22)

| Tuần | Nội dung | Lab và nguồn chính | Sản phẩm cho portfolio |
|---|---|---|---|
| 15 | Secure code review thủ công | OWASP Secure Code Review Cheat Sheet; Semgrep Academy | Báo cáo review một dự án mã nguồn mở |
| 16 | SAST, viết rule riêng, lọc cảnh báo sai | Semgrep Custom Rules | Bộ rule Semgrep có test |
| 17 | Threat modeling, thiết kế an toàn, ASVS 5.0 | OWASP Threat Modeling Cheat Sheet; ASVS | Threat model một tính năng thật hoặc mẫu |
| 18 | Chuỗi cung ứng phần mềm: SCA, SBOM, lộ secret | TryHackMe DevSecOps (bắt đầu, khoảng 27 giờ) | Quy trình xử lý thư viện có lỗ hổng |
| 19 | Bảo mật CI/CD, DAST | TryHackMe DevSecOps; OWASP ZAP | Pipeline có SAST, SCA, quét secret và DAST |
| 20 | Container và Kubernetes cơ bản | TryHackMe DevSecOps | Dockerfile và manifest đã gia cố |
| 21 | Cloud: IAM, lưu trữ, cấu hình sai | flaws.cloud; TryHackMe Defending AWS | Báo cáo các lỗi cấu hình đã tìm được |
| 22 | Quản lý lỗ hổng, logging, ứng cứu sự cố, NIST, ISO 27001, PCI DSS, luật dữ liệu cá nhân, bảo mật ứng dụng LLM | PortSwigger Web LLM attacks | Quy trình tiếp nhận và xử lý lỗ hổng |

## Giai đoạn 3: Đánh giá sẵn sàng đi làm (tuần 23–26)

| Tuần | Bài đánh giá | Trọng số |
|---|---|---|
| 23 | Pentest một ứng dụng bạn chưa từng thấy, có giới hạn thời gian | 30% |
| 24 | Review code (20%) và threat model (15%) cho một ứng dụng lạ | 35% |
| 25 | Báo cáo cho hai đối tượng: developer và quản lý (15%); phỏng vấn thử (20%) | 35% |
| 26 | Học lại và thi lại phần chưa đạt; hoàn thiện CV, portfolio | |

**Đạt** khi tổng từ 75/100 và không phần nào dưới 60% điểm của phần đó. Kết quả đo kỹ năng, không bảo đảm được tuyển.

## Đối chiếu với roadmap.sh/cyber-security

Đối chiếu trực tiếp với [roadmap gốc](https://roadmap.sh/cyber-security) ngày 30/12/2026. Roadmap này dành cho ngành an ninh mạng nói chung, nên có phần được học sâu hơn và có phần bị lược bớt cho hướng AppSec.

| Nhóm trên roadmap | Mức học | Tuần |
|---|---|---|
| Fundamental IT Skills (phần cứng, bộ ứng dụng văn phòng) | Bỏ qua, developer thường đã biết | |
| Operating Systems, ảo hóa | Linux đủ dùng; Windows và macOS không học riêng | 3–4 |
| Networking Knowledge | Đủ dùng; bỏ topology, NAS/SAN | 1–2 |
| Security: CIA, defense in depth, zero trust, Cyber Kill Chain, ATT&CK, red/blue team | Tổng quan | 5 |
| Security: xác thực, mật mã, PKI | Sâu ở phần web | 4, 6, 12 |
| Security: tấn công web, OWASP, công cụ pentest | Trọng tâm | 6–14, 23 |
| Security: chuẩn NIST, ISO, CIS; quản lý lỗ hổng; quy trình ứng cứu sự cố; SIEM và log | Tổng quan | 22 |
| Cloud Skills and Knowledge | Đủ dùng, tập trung AWS | 21 |
| Programming Skills | Dùng kỹ năng sẵn có; thêm Bash | 3, 15–16 |
| CTF và chứng chỉ | CTF qua lab hằng tuần; chứng chỉ tùy chọn | |

**Ngoài phạm vi:** Wi-Fi và tấn công mạng không dây, malware, reverse engineering, buffer overflow, forensics, threat hunting, lừa đảo qua yếu tố con người. Các phần này cần cho SOC hoặc red team hơn là AppSec.

**Thêm so với roadmap:** secure code review, threat modeling, SAST/DAST/SCA, bảo mật CI/CD, SBOM và API. Roadmap không có các mục riêng này, nhưng tin tuyển AppSec yêu cầu.

## Nguồn học

- [TryHackMe](https://tryhackme.com/paths): [Pre Security và các phòng miễn phí](https://tryhackme.com/resources/blog/free-cyber-security-learning-plan), [Web Application Pentesting](https://tryhackme.com/path/outline/webapppentesting) (34 phòng, khoảng 37 giờ), [DevSecOps](https://tryhackme.com/path/outline/devsecops) (18 phòng, khoảng 27 giờ). Một số nội dung cloud và nâng cao cần gói MAX, nên hãy kiểm tra trước khi tới tuần 21; xem [bảng giá](https://tryhackme.com/pricing).
- [PortSwigger Web Security Academy](https://portswigger.net/web-security/all-topics): miễn phí, cần tài khoản.
- OWASP: [Top 10:2025](https://owasp.org/Top10/2025/0x00_2025-Introduction/), [API Security Top 10 2023](https://owasp.org/www-project-api-security/), [ASVS 5.0](https://github.com/OWASP/ASVS), [Juice Shop](https://owasp.org/www-project-juice-shop/), [Threat Modeling](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html), [Secure Code Review](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html).
- [Cloudflare Learning Center](https://www.cloudflare.com/vi-vn/learning/): bài giải thích DNS, TLS, HTTPS bằng tiếng Việt.
- [Semgrep Academy](https://academy.semgrep.dev/collections): các khóa miễn phí.
- [OverTheWire](https://overthewire.org/wargames/) và [flaws.cloud](http://flaws.cloud/): thử thách Linux và AWS.

Chứng chỉ có thể cân nhắc sau tuần 14: [Burp Suite Certified Practitioner](https://portswigger.net/web-security/certification/how-it-works), thi thực hành 4 giờ, cần Burp Suite Professional. Không bắt buộc cho khóa này.
