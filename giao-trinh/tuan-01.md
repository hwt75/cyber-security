# Tuần 1: Mạng máy tính cho AppSec

**Cuối tuần bạn làm được:**

- Kể đúng thứ tự những gì xảy ra khi mở một trang web.
- Nhìn một địa chỉ IP và biết nó thuộc mạng nào, có đi được trên Internet không.
- Tìm nguyên nhân "không kết nối được" theo từng bước, thay vì đoán.

**Vì sao AppSec cần phần này:** nhiều lỗ hổng web thực chất là chuyện mạng. Ví dụ, lỗi SSRF cho phép kẻ tấn công mượn server của bạn để gọi vào mạng nội bộ. Không hiểu IP nội bộ thì không hiểu lỗi này nguy hiểm ở đâu.

| Buổi | Chủ đề | Phòng TryHackMe (Pre Security) |
|---|---|---|
| 1 | Dựng lab và hành trình của một request | Client-Server Basics; What is Networking? |
| 2 | Địa chỉ IP và subnet | Intro to LAN; OSI Model |
| 3 | TCP, UDP và cổng | Packets & Frames; Extending Your Network |
| 4 | DNS | DNS in Detail |
| 5 | Chẩn đoán lỗi và kiểm tra cuối tuần | Làm nốt phòng còn dở |

Phòng TryHackMe viết bằng tiếng Anh. Hãy đọc bài ở đây trước, sau đó mở phòng và dùng tính năng dịch trang của trình duyệt khi cần.

## Buổi 1: Dựng lab và hành trình của một request

| Phần | Việc | Thời gian |
|---|---|---|
| 1.1 | Dựng lab bằng Docker Desktop | 60 phút |
| 1.2 | Điều gì xảy ra khi mở một trang web | 30 phút |
| 1.3 | Các tầng mạng | 30 phút |
| 1.4 | Thực hành với `curl` | 60 phút |
| 1.5 | Phòng TryHackMe | 45 phút |
| 1.6 | Tự kiểm tra | 15 phút |

### 1.1 Dựng lab (60 phút)

Lab là một container Ubuntu chạy trên Docker Desktop. Bạn không cần cài Ubuntu vào Windows.

**Bước 1: Cài Docker Desktop.** Đã có Docker chạy được thì giữ nguyên và sang bước 2.

Docker cần một máy ảo Linux nhỏ để chạy container. Khóa này dùng **Docker VMM**, có sẵn trong Docker Desktop từ bản 4.101 cho máy x86. Không cần cài Hyper-V hay WSL 2.

1. Mở "Turn Windows features on or off", bật **Windows Hypervisor Platform** và **Virtual Machine Platform**, rồi khởi động lại máy.
2. Cài bản mới nhất từ [trang chính thức](https://docs.docker.com/desktop/setup/install/windows-install/).
3. Vào **Settings > General**, chọn Docker VMM nếu chưa được chọn.

Không thấy lựa chọn Docker VMM, hoặc bước 5 báo lỗi `iptables`? Hãy dùng WSL 2: chạy `wsl --install --no-distribution` trong PowerShell quyền Administrator, khởi động lại, rồi chọn WSL 2 trong Settings. Lệnh này không cài Ubuntu. Chọn xong rồi mới tạo container, vì khi đổi có thể bạn phải tạo lại `lab`.

**Bước 2: Kiểm tra Docker.** Mở Docker Desktop, chờ nó khởi động xong, rồi chạy trong PowerShell:

```powershell
docker run --rm hello-world
```

Thấy dòng `Hello from Docker!` là được.

**Bước 3: Tạo container `lab`.** Vẫn trong PowerShell:

```powershell
docker run -it --name lab --hostname lab --cap-add=NET_ADMIN --cap-add=NET_RAW ubuntu:24.04 bash
```

Dấu nhắc đổi thành `root@lab` là bạn đã ở trong container. Hai tùy chọn `--cap-add` cấp thêm quyền mạng cho container, cần cho `iptables` và `tcpdump` ở buổi 3.

**Bước 4: Cài công cụ.** Chạy bên trong container:

```bash
apt update
apt install -y sudo nmap dnsutils tcpdump netcat-openbsd iproute2 iptables iputils-ping curl ca-certificates python3 procps nano less
```

**Bước 5: Kiểm tra lab.** Cả hai lệnh phải chạy không báo lỗi:

```bash
curl -sI https://example.com | head -1     # có chữ HTTP và số 200
iptables -L -n | head -1                   # Chain INPUT (policy ACCEPT)
```

**Dùng lab hằng ngày** (chạy trong PowerShell):

| Việc | Lệnh |
|---|---|
| Bật lại lab | `docker start lab` |
| Mở một cửa sổ vào lab | `docker exec -it lab bash` |
| Tắt lab | `docker stop lab` |
| Chép file từ lab ra Windows | `docker cp lab:/root/ten-file .` |

- Gõ `exit` ở cửa sổ đầu tiên (cửa sổ `docker run`) sẽ tắt cả lab. Từ lần sau, hãy dùng `docker start` rồi `docker exec`.
- Tắt lab không mất file hay công cụ đã cài, nhưng các chương trình đang chạy sẽ dừng.
- `docker rm lab` **xóa hết** dữ liệu bên trong. Hãy chép bài làm ra ngoài trước.

**Lỗi thường gặp:**

| Thông báo | Cách xử lý |
|---|---|
| `Cannot connect to the Docker daemon` hoặc lỗi có chữ `docker_engine` | Docker Desktop chưa chạy. Mở nó lên và chờ khởi động xong |
| `The container name "/lab" is already in use` | Container đã có sẵn. Dùng `docker start lab`, không tạo lại |
| `iptables ... Permission denied` | Container được tạo thiếu `--cap-add=NET_ADMIN`. Chép bài ra, chạy `docker rm -f lab`, rồi làm lại từ bước 3 |

**Từ đây, mọi khối lệnh `bash` chạy bên trong container**, trừ khi bài ghi là PowerShell.

### 1.2 Điều gì xảy ra khi mở một trang web (30 phút)

Bạn gõ `https://example.com` và nhấn Enter. Các bước chính là:

1. **Phân tích URL.** Trình duyệt tách ra giao thức `https`, tên miền `example.com`, cổng mặc định 443 và đường dẫn `/`.
2. **Hỏi DNS.** Máy tính liên lạc với nhau bằng địa chỉ IP, nên trình duyệt phải đổi tên miền thành IP. Nó xem cache trước, không có mới đi hỏi.
3. **Mở kết nối TCP** tới IP đó ở cổng 443, bằng ba gói tin qua lại (buổi 3).
4. **Bắt tay TLS.** Server gửi chứng chỉ, trình duyệt kiểm tra, rồi hai bên thống nhất khóa mã hóa. Tuần 2 học kỹ phần này.
5. **Gửi HTTP request** qua kênh đã mã hóa, ví dụ `GET /`.
6. **Server xử lý và trả response.** Trước ứng dụng thường có reverse proxy hoặc load balancer.
7. **Trình duyệt hiển thị trang** và gửi thêm request cho CSS, JavaScript, ảnh.

Trình duyệt mới có thể dùng HTTP/3, chạy trên QUIC và UDP thay cho TCP. Trình tự trên vẫn là cách phổ biến và dễ học nhất.

### 1.3 Các tầng mạng (30 phút)

Mỗi tầng lo một việc và không cần biết chi tiết của tầng khác. Mô hình TCP/IP có bốn tầng:

| Tầng | Trả lời câu hỏi | Ví dụ |
|---|---|---|
| Ứng dụng | Nói nội dung gì? | HTTP, DNS, SSH |
| Vận chuyển | Gửi tới chương trình nào trên máy đích? | TCP, UDP, số cổng |
| Internet | Gửi tới máy nào? | IP |
| Liên kết | Đi qua đường dây hay sóng nào? | Ethernet, Wi-Fi |

Mô hình OSI chia thành 7 tầng. Khi nghe "tường lửa tầng 4", người ta nói về IP và cổng. "Tường lửa tầng 7" (WAF) thì đọc được cả nội dung HTTP.

### 1.4 Thực hành với `curl` (60 phút)

`curl` gửi request giống trình duyệt, nhưng cho bạn thấy từng bước. Chạy trong container:

```bash
curl -v -o /dev/null https://example.com
```

Dòng bắt đầu bằng `*` là thông tin kết nối, `>` là thứ bạn gửi, `<` là thứ server trả. Kết quả của bạn sẽ có các dòng tương tự (đã rút gọn, IP và phiên bản có thể khác):

```
* Host example.com:443 was resolved.
*   Trying <địa chỉ IP>:443...
* Connected to example.com (<địa chỉ IP>) port 443
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
* TLSv1.3 (IN), TLS handshake, Certificate (11):
* SSL connection using TLSv1.3 / ...
> GET / HTTP/2
> Host: example.com
< HTTP/2 200
< content-type: text/html
```

**Bài 1.** Chép các dòng trên máy bạn và ghi số bước (2 đến 6) bên cạnh từng dòng.

**Bài 2.** Đo thời gian từng bước:

```bash
curl -s -o /dev/null -w 'DNS: %{time_namelookup}s\nTCP: %{time_connect}s\nTLS: %{time_appconnect}s\nTong: %{time_total}s\n' https://example.com
```

Các số này cộng dồn từ lúc bắt đầu. Thời gian riêng cho TLS bằng dòng TLS trừ dòng TCP. Bước nào tốn thời gian nhất?

**Bài 3.** Làm hỏng từng bước và xem lỗi thay đổi ra sao:

```bash
curl https://khong-ton-tai.invalid      # hỏng ở bước 2
curl http://127.0.0.1:9999              # hỏng ở bước 3
curl https://expired.badssl.com         # hỏng ở bước 4: chứng chỉ hết hạn
curl -I https://example.com/khong-co    # kết nối tốt, xem mã trạng thái ở bước 6
```

Ghi lại mỗi lệnh báo lỗi gì. Khi đi làm, chỉ cần đọc thông báo lỗi là bạn biết nên tìm nguyên nhân ở bước nào.

**Góc nhìn bảo mật:** `curl -k` bỏ qua kiểm tra chứng chỉ, tương tự `rejectUnauthorized: false` trong Node.js hoặc một `TrustManager` chấp nhận mọi chứng chỉ trong Java. Code chạy thật mà có những thứ này thì kẻ đứng giữa có thể giả làm server. Đây là lỗi bạn sẽ gặp khi review code.

### 1.5 Phòng TryHackMe (45 phút)

Trong path Pre Security, làm **Client-Server Basics** và **What is Networking?**. Làm không kịp thì để sang buổi 5.

### 1.6 Tự kiểm tra (15 phút)

Đóng tài liệu và viết ra giấy:

1. Bảy bước từ lúc nhấn Enter tới khi trang hiện ra.
2. `Could not resolve host` là hỏng ở bước nào? `Connection refused` hoặc `Couldn't connect to server` là hỏng ở bước nào?
3. "Tường lửa tầng 7" thấy được gì mà "tường lửa tầng 4" không thấy?

<details><summary>Đáp án</summary>

1. Xem lại mục 1.2.
2. Bước 2 (DNS). Bước 3 (TCP).
3. Nội dung HTTP như đường dẫn, header và body. Với HTTPS, nó phải được cấu hình để giải mã thì mới đọc được.

</details>

---

## Buổi 2: Địa chỉ IP và subnet

Địa chỉ IPv4 có 32 bit, viết thành 4 số từ 0 đến 255, ví dụ `192.168.1.70`. Địa chỉ gồm hai phần: phần **mạng** (giống tên đường) và phần **máy** (giống số nhà).

Ký hiệu `/24` nghĩa là 24 bit đầu là phần mạng. Còn lại 8 bit cho máy.

**Số địa chỉ gán được cho máy = 2^(32 − số sau dấu gạch) − 2.** Trừ 2 vì địa chỉ đầu là tên mạng, địa chỉ cuối là broadcast (gửi cho tất cả).

| Mạng | Số máy | Địa chỉ mạng | Broadcast |
|---|---|---|---|
| `192.168.1.0/24` | 254 | 192.168.1.0 | 192.168.1.255 |
| `192.168.1.0/26` | 62 | 192.168.1.0 | 192.168.1.63 |
| `172.16.40.0/22` | 1022 | 172.16.40.0 | 172.16.43.255 |

Số sau dấu gạch càng **lớn** thì mạng càng **nhỏ**.

### Các dải địa chỉ cần thuộc

| Dải | Ý nghĩa |
|---|---|
| `10.0.0.0/8` | Mạng nội bộ |
| `172.16.0.0/12` (172.16 đến 172.31) | Mạng nội bộ |
| `192.168.0.0/16` | Mạng nội bộ |
| `127.0.0.0/8` | Chính máy này (localhost) |
| `169.254.0.0/16` | Link-local. Trên nhiều nền tảng cloud, `169.254.169.254` là nơi server lấy thông tin và quyền truy cập của nó |

Địa chỉ nội bộ không được định tuyến trên Internet. Máy ở nhà ra ngoài được nhờ **NAT**: router thay địa chỉ nội bộ bằng địa chỉ công khai của nó.

**Góc nhìn bảo mật:** địa chỉ nội bộ không có nghĩa là an toàn. Nếu ứng dụng nhận URL từ người dùng rồi tự tải về, kẻ tấn công có thể đưa `http://10.0.0.5/admin` hoặc `http://169.254.169.254/`. Server nằm bên trong nên gọi được. Đó là SSRF, học ở tuần 9.

### Thực hành

```bash
ip -4 addr        # IP của máy, kèm /số
ip route          # dòng "default via" là gateway, cửa ra khỏi mạng
curl -s https://ifconfig.me; echo   # IP công khai của bạn
```

Địa chỉ trong container thường có dạng `172.17.0.x`, thuộc dải nội bộ `172.16.0.0/12`. Đó là mạng riêng do Docker tạo ra. Giờ chạy `ipconfig` trong PowerShell để xem địa chỉ của Windows, thường là `192.168.x.x`.

Bạn có ba địa chỉ khác nhau. Gói tin từ lab ra Internet đi qua NAT hai lần: Docker đổi sang địa chỉ của máy bạn, rồi router đổi sang địa chỉ công khai. Hãy vẽ đường đi đó ra giấy.

**Bài tập (làm bằng tay trước):**

1. `10.20.0.0/28` có bao nhiêu địa chỉ cho máy?
2. `192.168.1.70` có thuộc `192.168.1.0/26` không?
3. `172.32.0.1` có phải địa chỉ nội bộ không?

<details><summary>Đáp án</summary>

1. 2^4 − 2 = 14.
2. Không. Mạng này kết thúc ở 192.168.1.63.
3. Không. Dải nội bộ dừng ở 172.31.255.255.

</details>

---

## Buổi 3: TCP, UDP và cổng

IP đưa gói tin tới đúng máy. **Cổng** (0 đến 65535) đưa nó tới đúng chương trình.

| Cổng | Dịch vụ | Có nên mở ra Internet? |
|---|---|---|
| 22 | SSH | Hạn chế theo IP hoặc qua VPN |
| 53 | DNS | Chỉ khi bạn vận hành máy chủ DNS công khai |
| 80, 443 | HTTP, HTTPS | Có, với website công khai |
| 3306 | MySQL | Không |
| 5432 | PostgreSQL | Không |
| 6379 | Redis | Không |
| 27017 | MongoDB | Không |

Số cổng chỉ là quy ước. Dịch vụ nào cũng có thể chạy ở cổng khác.

### TCP và UDP

**TCP** mở kết nối trước, đánh số dữ liệu, gửi lại phần bị mất. Kết nối mở bằng ba bước:

```
Máy bạn → Server:  SYN       "Tôi muốn kết nối"
Server → Máy bạn:  SYN-ACK   "Đồng ý, tôi sẵn sàng"
Máy bạn → Server:  ACK       "Bắt đầu nhé"
```

**UDP** gửi luôn, không bắt tay, không tự gửi lại. Nó hợp với gọi video và DNS, nơi độ trễ quan trọng hơn hoặc ứng dụng tự xử lý mất gói.

### Ba trạng thái cổng

| Trạng thái | Điều xảy ra | Ý nghĩa thường gặp |
|---|---|---|
| `open` | Server trả SYN-ACK | Có chương trình đang lắng nghe |
| `closed` | Server trả RST (từ chối ngay) | Tới được máy, nhưng không có chương trình ở cổng đó |
| `filtered` | Không có trả lời, hoặc bị chặn | Thường có tường lửa ở giữa |

Đây là mẹo chẩn đoán hữu ích nhất tuần này: **bị từ chối ngay** (`Connection refused`) thường là dịch vụ chưa chạy. **Chờ rất lâu rồi hết giờ** (`timed out`) thường là tường lửa.

### Thực hành

Mở ba cửa sổ PowerShell, mỗi cửa sổ vào lab bằng `docker exec -it lab bash`.

Cửa sổ 1, chạy một web server chỉ nghe bên trong container. Chạy trong thư mục trống, vì server này hiển thị mọi file trong thư mục hiện tại:

```bash
mkdir -p ~/lab-tuan1 && cd ~/lab-tuan1
python3 -m http.server 8080 --bind 127.0.0.1
```

Cửa sổ 2:

```bash
ss -tlnp | grep ':8080'          # chương trình nào đang nghe cổng 8080
nc -zv -w 2 127.0.0.1 8080       # succeeded
nc -zv -w 2 127.0.0.1 8081       # Connection refused
```

Viết `grep ':8080'` liền nhau và có dấu nháy. Nếu viết `grep : 8080`, lệnh sẽ hiểu `8080` là tên file cần tìm.

Tạo một cổng bị tường lửa chặn, rồi quét:

```bash
sudo iptables -A INPUT -p tcp --dport 8082 -j DROP
nmap -p 8080,8081,8082 127.0.0.1
sudo iptables -D INPUT -p tcp --dport 8082 -j DROP    # nhớ gỡ luật
```

Kết quả mong đợi là `open`, `closed`, `filtered`. Đối chiếu với bảng ở trên.

Nhìn tận mắt ba bước bắt tay. Cửa sổ 2 chạy lệnh dưới đây, sau đó sang cửa sổ 3 và chạy `curl http://127.0.0.1:8080/`:

```bash
sudo tcpdump -i lo -nn 'tcp port 8080' -c 12
```

Ba dòng đầu có `Flags [S]`, `[S.]`, `[.]`. Đó là SYN, SYN-ACK, ACK.

**Thử nghiệm về `--bind`:** khi server ở cửa sổ 1 vẫn chạy, mở `http://localhost:8080` bằng trình duyệt trên Windows. Trang không mở được, dù `curl` trong container chạy tốt. `127.0.0.1` của container và của Windows là hai nơi khác nhau, và container `lab` cũng chưa công bố cổng nào ra ngoài.

`127.0.0.1` chỉ nhận kết nối từ chính máy (hoặc container) đó, còn `0.0.0.0` nhận từ mọi card mạng. Khi công bố cổng của container ra máy thật cũng cần cẩn thận: `-p 3306:3306` mặc định mở trên mọi card mạng, còn `-p 127.0.0.1:3306:3306` chỉ mở cho máy bạn. Hãy xem lại các file `docker-compose.yml` bạn từng viết.

> Chỉ quét máy của bạn hoặc lab được phép. Quét hệ thống của người khác khi chưa được đồng ý có thể vi phạm pháp luật.

---

## Buổi 4: DNS

DNS đổi tên miền thành thông tin, chủ yếu là IP. Khi không có cache, việc tìm diễn ra như sau:

1. Máy bạn hỏi **resolver** (của nhà mạng, hoặc `1.1.1.1`, `8.8.8.8`).
2. Resolver hỏi máy chủ **root**: "ai quản lý `.com`?"
3. Resolver hỏi máy chủ **.com**: "ai quản lý `example.com`?"
4. Resolver hỏi máy chủ **có thẩm quyền** của `example.com` và nhận IP.
5. Resolver trả lời máy bạn và lưu cache theo thời gian **TTL**.

| Bản ghi | Chứa gì |
|---|---|
| A / AAAA | Địa chỉ IPv4 / IPv6 |
| CNAME | Tên khác trỏ tới tên này |
| MX | Máy chủ nhận email |
| NS | Máy chủ có thẩm quyền |
| TXT | Văn bản, hay dùng để xác minh tên miền và chống giả mạo email |

### Góc nhìn bảo mật

- **Subdomain takeover:** `blog.congty.com` có CNAME trỏ tới một dịch vụ bên ngoài. Công ty hủy dịch vụ nhưng quên xóa bản ghi. Người khác đăng ký lại tên đó và điều khiển được nội dung ở `blog.congty.com`.
- **DNS thường không mã hóa.** Người cùng mạng có thể thấy bạn hỏi tên miền nào, kể cả khi trang dùng HTTPS. DNS over HTTPS giảm được vấn đề này.
- **Kiểm tra tên miền không đủ để chặn SSRF**, vì kẻ tấn công có thể cho tên miền của họ trỏ về IP nội bộ.

### Thực hành

```bash
dig +short example.com A
dig +short gmail.com MX
dig +short example.com NS
dig +trace example.com        # xem đủ các bước root, .com, example.com
dig example.com | grep -A2 'ANSWER SECTION'
```

Số đứng trước chữ `IN` là TTL, tính bằng giây. Chạy lệnh cuối hai lần cách nhau vài giây và xem TTL thay đổi thế nào. Một số mạng chặn `+trace`; nếu lỗi, hãy bỏ qua lệnh đó.

Đọc thêm bằng tiếng Việt: vào [Cloudflare Learning Center](https://www.cloudflare.com/vi-vn/learning/) và mở bài "DNS là gì?".

---

## Buổi 5: Chẩn đoán lỗi và kiểm tra cuối tuần

"Ping được B nhưng không mở được web trên B." Đi từ dưới lên, mỗi bước loại bỏ một nguyên nhân:

| Bước | Lệnh | Nếu thất bại |
|---|---|---|
| 1. Tên miền ra đúng IP không? | `dig +short ten-mien` | Lỗi DNS hoặc bản ghi cũ |
| 2. Có tới được máy không? | `ping IP` | Lỗi định tuyến, máy tắt, hoặc máy chặn ping |
| 3. Cổng có mở không? | `nc -zv -w 2 IP 443` | Refused: dịch vụ chưa chạy hoặc sai cổng. Timeout: tường lửa |
| 4. Trên server, dịch vụ nghe ở đâu? | `ss -tlnp` | Chỉ nghe `127.0.0.1` nên bên ngoài không vào được |
| 5. HTTP trả gì? | `curl -v https://ten-mien` | Lỗi chứng chỉ, proxy, hoặc ứng dụng (4xx, 5xx) |

Ping dùng ICMP, không dùng cổng. Vì vậy, ping được không chứng minh web chạy được, và ngược lại.

### Sản phẩm tuần 1: Phiếu chẩn đoán

Tự tạo ba lỗi, rồi ghi lại triệu chứng, lệnh đã dùng và kết luận:

Làm cả ba bên trong container `lab`:

1. Tắt web server ở cổng 8080 rồi truy cập.
2. Dùng `iptables` chặn cổng 8080 khi server vẫn chạy. Nhớ gỡ luật sau khi xong.
3. Truy cập bằng một tên miền không tồn tại, ví dụ `khong-ton-tai.invalid`.

### Kiểm tra cuối tuần (30 phút, không tra cứu, 20 điểm)

Gửi câu trả lời vào thread của dự án.

1. (4 điểm) Kể các bước từ lúc nhấn Enter tới khi trang `https://shop.vn` hiện ra.
2. (3 điểm) `10.8.0.0/27` có bao nhiêu địa chỉ cho máy? Người trên Internet kết nối thẳng tới `10.8.0.5` được không, vì sao?
3. (3 điểm) `curl` báo `Connection refused`. Bạn nghĩ tới nguyên nhân gì trước? Nếu là `timed out` thì sao?
4. (4 điểm) Một đồng nghiệp chạy `docker run -p 3306:3306 mysql` trên server có IP công khai. Nêu rủi ro và cách sửa.
5. (3 điểm) Subdomain takeover xảy ra thế nào? Phòng ra sao?
6. (3 điểm) Ứng dụng cho nhập URL ảnh rồi tự tải về. Vì sao địa chỉ `169.254.169.254` đáng lo?

**Đạt từ 14/20.** Dưới mức đó, chúng ta học lại đúng phần bị sai trước khi sang tuần 2.

## Thuật ngữ tuần 1

| Tiếng Anh | Nghĩa |
|---|---|
| request / response | yêu cầu / phản hồi |
| handshake | bắt tay, thiết lập kết nối |
| subnet | mạng con |
| gateway | cửa ra khỏi mạng nội bộ |
| listening port | cổng đang lắng nghe |
| connection refused | kết nối bị từ chối |
| timed out | hết thời gian chờ |
| firewall | tường lửa |
| resolve (a domain) | phân giải (tên miền) thành IP |
| packet | gói tin |
| authoritative server | máy chủ có thẩm quyền |
| expose (a port) | để lộ, mở (cổng) ra ngoài |
