# Lab 2.1: Sự cố mất mạng do service DHCP Client bị Disabled

> Bài thực hành (home lab) trên máy ảo, thuộc Tuần 2: Xử lý sự cố Windows.
> Ngày thực hiện: 03/12/2026

---

## 1. Mục tiêu

- Tự gây ra một sự cố mạng phổ biến trên Windows: tắt service DHCP Client.
- Nhận biết triệu chứng, chẩn đoán nguyên nhân bằng `ipconfig`, `services.msc` và log hệ thống.
- Sửa lỗi, xác nhận mạng hoạt động trở lại và ghi lại theo dạng ticket.

## 2. Môi trường

| Hạng mục | Thông tin |
|---|---|
| Phần mềm ảo hóa | Oracle VirtualBox |
| Hệ điều hành VM | Windows 10 (version 10.0.18363.476) |
| Tên máy | Oprekin-PC |
| Tài khoản | MingJin (quyền Administrator) |
| RAM / ổ đĩa của VM | _(điền thông tin)_ |
| IP bình thường trước khi gây lỗi | 10.0.2.15 / 255.255.255.0, gateway 10.0.2.2 |

> Trước khi gây lỗi nên chụp Snapshot của VM để quay lại nếu làm hỏng hệ thống.

## 3. Kiến thức nền

- **DHCP Client** là service giúp máy tự xin địa chỉ IP, subnet mask, gateway và DNS từ máy chủ DHCP (router hoặc VirtualBox).
- Khi không xin được IP, Windows tự gán địa chỉ tạm dạng `169.254.x.x` (**APIPA**). Địa chỉ này chỉ dùng được trong mạng nội bộ cục bộ, không ra Internet.
- Một số service khác phụ thuộc vào DHCP Client, ví dụ **Network Location Awareness (NlaSvc)** và **WinHTTP Web Proxy Auto-Discovery**. Khi DHCP Client không chạy, các service này cũng lỗi theo.

## 4. Các bước thực hiện

### 4.1. Gây lỗi

1. Mở `services.msc` (Win + R, gõ `services.msc`).
2. Chuột phải **DHCP Client** → **Properties**.
3. Ở ô **Startup type** chọn **Disabled** → **Apply** → **OK**.
4. Thử bấm **Stop** để dừng service đang chạy.

![Cửa sổ Properties của DHCP Client với Startup type là Disabled](images/01-dhcp-disabled.png)

### 4.2. Quan sát triệu chứng

**Lần 1: ngay sau khi Disabled (chưa restart).**

- Bấm Stop báo **Error 5: Access is denied**. Service lõi của Windows không cho dừng thủ công khi đang chạy.
- Chạy `ipconfig /release` rồi `ipconfig /renew`: máy vẫn xin lại được IP `10.0.2.15`, mạng vẫn bình thường.
- Lý do: service vẫn đang chạy, Disabled chỉ có hiệu lực ở lần khởi động tiếp theo.

![Lỗi Error 5 khi Stop service](images/02-error-5-access-denied.png)

**Lần 2: sau khi restart VM.**

- Chạy `ipconfig` cho kết quả:

```
Autoconfiguration IPv4 Address. . : 169.254.230.232
Subnet Mask . . . . . . . . . . . : 255.255.0.0
Default Gateway . . . . . . . . . : fe80::2%8
```

- Máy không còn IP `10.0.2.15` và không có gateway IPv4. Đây là triệu chứng APIPA.

![Kết quả ipconfig hiện địa chỉ 169.254.x.x](images/03-ipconfig-apipa.png)

### 4.3. Chẩn đoán

**Bước 1: kiểm tra IP.** `ipconfig` hiện `169.254.230.232`, nghĩa là máy không xin được IP từ DHCP.

**Bước 2: kiểm tra service.** Trong `services.msc`, DHCP Client có Startup type là **Disabled**.

**Bước 3: đọc log hệ thống.** Máy ảo này không có Event Viewer (`eventvwr.msc` báo "Windows cannot find"), nên đọc log System bằng dòng lệnh:

```
wevtutil qe System /c:20 /rd:true /f:text
```

Các sự kiện quan trọng trong log:

| Event ID | Nguồn | Nội dung chính |
|---|---|---|
| 7001 | Service Control Manager | **Network Location Awareness** phụ thuộc vào DHCP Client nhưng không khởi động được vì service bị disabled |
| 7001 | Service Control Manager | **WinHTTP Web Proxy Auto-Discovery** không khởi động được vì cùng nguyên nhân |
| 7001 | Service Control Manager | **Network List Service** lỗi vì phụ thuộc vào Network Location Awareness |
| 10005 | DistributedCOM | Lỗi `1068`: service phụ thuộc không khởi động được |

![Log System đọc bằng wevtutil](images/04-wevtutil-log.png)

### 4.4. Nguyên nhân gốc

Service **DHCP Client bị Disabled** nên không chạy sau khi khởi động. Hệ quả:

```
DHCP Client bị tắt
   → Network Location Awareness không khởi động được
      → Network List Service lỗi
   → Máy không xin được IP → IP 169.254.x.x → mất mạng
```

Các lỗi 7001 và 10005 trong log chỉ là hậu quả dây chuyền, không phải các sự cố riêng.

### 4.5. Cách sửa

1. Mở `services.msc` → chuột phải **DHCP Client** → **Properties**.
2. Startup type chọn **Automatic** → **Apply** → bấm **Start** → **OK**.
3. Trong CMD (Administrator) chạy:

```
ipconfig /renew
ipconfig
```

Nếu nút Start báo lỗi, dùng lệnh thay thế trong CMD Admin:

```
sc config dhcp start= auto
net start dhcp
```

Nếu vẫn chưa được thì restart VM.

### 4.6. Xác nhận đã sửa

- [ ] `ipconfig` hiện lại IPv4 `10.0.2.15` và gateway `10.0.2.2`
- [ ] Mở được trang web
- [ ] DHCP Client có Status là **Running** và Startup type là **Automatic**

![Kết quả ipconfig sau khi sửa](images/05-ipconfig-fixed.png)

## 5. Lỗi gặp phải trong quá trình làm

| Vấn đề | Nguyên nhân | Cách xử lý |
|---|---|---|
| Stop service báo Error 5 (Access is denied) | DHCP Client là service lõi, Windows không cho dừng thủ công | Đặt Disabled rồi restart VM để có hiệu lực |
| Sau khi Disabled vẫn `ipconfig /renew` thành công | Service vẫn đang chạy, chưa restart | Restart VM bằng Start → Power → Restart |
| Không mở được Event Viewer | Bản Windows này không có `eventvwr.msc` | Đọc log bằng `wevtutil` |

## 6. Phòng tránh

- Không tắt service hệ thống khi không hiểu rõ phụ thuộc của nó.
- Khi máy có IP dạng `169.254.x.x`, kiểm tra DHCP Client trong `services.msc` trước, sau đó kiểm tra router/DHCP server và cáp mạng.
- Khi nhiều service lỗi cùng lúc, đọc dòng "depends on... which failed to start" trong log để tìm service gốc.

## 7. Ticket mẫu

| Trường | Nội dung |
|---|---|
| **Tiêu đề** | Máy không có mạng, IP dạng 169.254.x.x |
| **Mức độ** | Trung bình (người dùng không truy cập được Internet) |
| **Triệu chứng** | Mất kết nối mạng. `ipconfig` hiện 169.254.230.232, không có gateway IPv4 |
| **Chẩn đoán** | Chạy `ipconfig`; kiểm tra `services.msc`; đọc log System bằng `wevtutil` thấy Event 7001 của NlaSvc và WinHTTP Auto-Discovery do DHCP Client bị disabled |
| **Nguyên nhân gốc** | Service DHCP Client có Startup type là Disabled |
| **Cách xử lý** | Đặt Startup type = Automatic, Start service, chạy `ipconfig /renew` |
| **Kết quả** | _(điền sau khi sửa xong: IP trở lại, vào được web)_ |
| **Phòng tránh** | Không tắt service hệ thống; kiểm tra DHCP Client đầu tiên khi gặp IP 169.254.x.x |

## 8. Bài học và câu hỏi phỏng vấn

- **IP 169.254.x.x nghĩa là gì?** Máy không xin được IP từ DHCP và tự gán địa chỉ APIPA.
- **Vì sao tắt một service lại gây nhiều lỗi?** Vì các service phụ thuộc lẫn nhau. Lỗi gốc nằm ở service cuối chuỗi phụ thuộc.
- **Vì sao Disabled xong mà mạng chưa mất ngay?** Service đang chạy không bị dừng, Disabled chỉ có hiệu lực từ lần khởi động sau.
- **Khi không có Event Viewer thì làm sao?** Dùng `wevtutil` hoặc `Get-WinEvent` trong PowerShell để đọc log.

## 9. Dòng ghi vào CV

> Tái hiện và khắc phục sự cố mất mạng do service DHCP Client bị vô hiệu hóa trên Windows 10 (VirtualBox); chẩn đoán bằng ipconfig, services.msc và log hệ thống, soạn ticket ghi lại nguyên nhân và cách xử lý.
