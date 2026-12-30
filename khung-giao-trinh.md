# Khung giáo trình AppSec 24 tuần

Mỗi tuần 5 buổi, mỗi buổi 4 giờ. Số tuần là ước lượng và sẽ được chỉnh theo kết quả [bài kiểm tra đầu vào](kiem-tra-dau-vao.md).

Một tuần thường gồm: 1 buổi lý thuyết, 3 buổi lab, 1 buổi sửa lỗi trong code và viết ghi chú.

## Giai đoạn 1: Nền tảng và bảo mật web (tuần 1–12)

| Tuần | Nội dung | Lab và nguồn chính | Sản phẩm |
|---|---|---|---|
| 1 | TCP/IP, DNS, HTTP, TLS, tường lửa | TryHackMe Pre Security (khoảng 19 giờ) | Phân tích một phiên HTTPS bằng Wireshark |
| 2 | Linux, quyền file, tiến trình, Bash; dựng lab | OverTheWire Bandit; Juice Shop chạy bằng Docker; Burp Suite Community | Lab chạy được, có ghi chú cài đặt |
| 3 | Khái niệm cốt lõi (CIA, defense in depth, zero trust, ATT&CK); same-origin policy, cookie, session; OWASP Top 10:2025 | OWASP Top 10; TryHackMe Web Application Pentesting (bắt đầu) | Bảng nối 10 nhóm lỗi với code bạn từng viết |
| 4 | Access control, authentication | PortSwigger | Tái hiện và vá một lỗi IDOR |
| 5 | SQL, NoSQL, command injection | PortSwigger | Vá injection, kèm test tự động |
| 6 | XSS, CSRF, CORS, clickjacking | PortSwigger | Cấu hình CSP cho một app nhỏ |
| 7 | SSRF, path traversal, file upload, XXE | PortSwigger | Module upload an toàn |
| 8 | **Kiểm tra giữa kỳ 1** | Juice Shop | Báo cáo 5 lỗi, có mức độ và cách vá |
| 9 | Bảo mật API: OWASP API Top 10 2023, GraphQL | PortSwigger API testing | Checklist kiểm thử API |
| 10 | Mật mã ứng dụng, băm mật khẩu, JWT, OAuth | PortSwigger | Review luồng đăng nhập một app |
| 11 | Business logic, race condition, deserialization, SSTI, prototype pollution | PortSwigger | Tái hiện và vá một race condition |
| 12 | **Kiểm tra giữa kỳ 2** | Ứng dụng do Claude giao | Báo cáo pentest hoàn chỉnh |

## Giai đoạn 2: Kỹ năng AppSec (tuần 13–20)

| Tuần | Nội dung | Lab và nguồn chính | Sản phẩm cho portfolio |
|---|---|---|---|
| 13 | Secure code review thủ công | OWASP Secure Code Review Cheat Sheet; Semgrep Academy | Báo cáo review một dự án mã nguồn mở |
| 14 | SAST, viết rule riêng, lọc cảnh báo sai | Semgrep Custom Rules | Bộ rule Semgrep có test |
| 15 | Threat modeling, thiết kế an toàn, ASVS 5.0 | OWASP Threat Modeling Cheat Sheet; ASVS | Threat model một tính năng thật hoặc mẫu |
| 16 | Chuỗi cung ứng phần mềm: SCA, SBOM, lộ secret | TryHackMe DevSecOps (bắt đầu, khoảng 27 giờ) | Quy trình xử lý thư viện có lỗ hổng |
| 17 | Bảo mật CI/CD, DAST | TryHackMe DevSecOps; OWASP ZAP | Pipeline có SAST, SCA, quét secret và DAST |
| 18 | Container và Kubernetes cơ bản | TryHackMe DevSecOps | Dockerfile và manifest đã gia cố |
| 19 | Cloud: IAM, lưu trữ, cấu hình sai | flaws.cloud; TryHackMe Defending AWS | Báo cáo các lỗi cấu hình đã tìm được |
| 20 | Quản lý lỗ hổng, logging, ứng cứu sự cố, NIST, ISO 27001, PCI DSS, luật dữ liệu cá nhân, bảo mật ứng dụng LLM | PortSwigger Web LLM attacks | Quy trình tiếp nhận và xử lý lỗ hổng |

## Giai đoạn 3: Đánh giá sẵn sàng đi làm (tuần 21–24)

| Tuần | Bài đánh giá | Trọng số |
|---|---|---|
| 21 | Pentest một ứng dụng bạn chưa từng thấy, có giới hạn thời gian | 30% |
| 22 | Review code (20%) và threat model (15%) cho một ứng dụng lạ | 35% |
| 23 | Báo cáo cho hai đối tượng: developer và quản lý (15%); phỏng vấn thử (20%) | 35% |
| 24 | Học lại và thi lại phần chưa đạt; hoàn thiện CV, portfolio | |

**Đạt** khi tổng từ 75/100 và không phần nào dưới 60% điểm của phần đó. Kết quả đo kỹ năng, không bảo đảm được tuyển.

## Đối chiếu với roadmap.sh/cyber-security

Đối chiếu trực tiếp với [roadmap gốc](https://roadmap.sh/cyber-security) ngày 30/12/2026. Roadmap này dành cho ngành an ninh mạng nói chung, nên có phần được học sâu hơn và có phần bị lược bớt cho hướng AppSec.

| Nhóm trên roadmap | Mức học | Tuần |
|---|---|---|
| Fundamental IT Skills (phần cứng, bộ ứng dụng văn phòng) | Bỏ qua, developer thường đã biết | |
| Operating Systems, ảo hóa | Linux đủ dùng; Windows và macOS không học riêng | 2 |
| Networking Knowledge | Đủ dùng; bỏ topology, NAS/SAN | 1 |
| Security: CIA, defense in depth, zero trust, Cyber Kill Chain, ATT&CK, red/blue team | Tổng quan | 3 |
| Security: xác thực, mật mã, PKI | Sâu ở phần web | 4, 10 |
| Security: tấn công web, OWASP, công cụ pentest | Trọng tâm | 4–12, 21 |
| Security: chuẩn NIST, ISO, CIS; quản lý lỗ hổng; quy trình ứng cứu sự cố; SIEM và log | Tổng quan | 20 |
| Cloud Skills and Knowledge | Đủ dùng, tập trung AWS | 19 |
| Programming Skills | Dùng kỹ năng sẵn có; thêm Bash | 2, 13–14 |
| CTF và chứng chỉ | CTF qua lab hằng tuần; chứng chỉ tùy chọn | |

**Ngoài phạm vi:** Wi-Fi và tấn công mạng không dây, malware, reverse engineering, buffer overflow, forensics, threat hunting, lừa đảo qua yếu tố con người. Các phần này cần cho SOC hoặc red team hơn là AppSec.

**Thêm so với roadmap:** secure code review, threat modeling, SAST/DAST/SCA, bảo mật CI/CD, SBOM và API. Roadmap không có các mục riêng này, nhưng tin tuyển AppSec yêu cầu.

## Nguồn học

- [TryHackMe](https://tryhackme.com/paths): [Pre Security và các phòng miễn phí](https://tryhackme.com/resources/blog/free-cyber-security-learning-plan), [Web Application Pentesting](https://tryhackme.com/path/outline/webapppentesting) (34 phòng, khoảng 37 giờ), [DevSecOps](https://tryhackme.com/path/outline/devsecops) (18 phòng, khoảng 27 giờ). Gói miễn phí chỉ vào được một phần learning path; xem [bảng giá](https://tryhackme.com/pricing).
- [PortSwigger Web Security Academy](https://portswigger.net/web-security/all-topics): miễn phí, cần tài khoản.
- OWASP: [Top 10:2025](https://owasp.org/Top10/2025/0x00_2025-Introduction/), [API Security Top 10 2023](https://owasp.org/www-project-api-security/), [ASVS 5.0](https://github.com/OWASP/ASVS), [Juice Shop](https://owasp.org/www-project-juice-shop/), [Threat Modeling](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html), [Secure Code Review](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html).
- [Semgrep Academy](https://academy.semgrep.dev/collections): các khóa miễn phí.
- [OverTheWire](https://overthewire.org/wargames/) và [flaws.cloud](http://flaws.cloud/): thử thách Linux và AWS.

Chứng chỉ có thể cân nhắc sau tuần 12: [Burp Suite Certified Practitioner](https://portswigger.net/web-security/certification/how-it-works), thi thực hành 4 giờ, cần Burp Suite Professional. Không bắt buộc cho khóa này.
