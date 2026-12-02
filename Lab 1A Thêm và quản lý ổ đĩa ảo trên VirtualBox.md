# Lab 1A: Thêm và quản lý ổ đĩa ảo trên VirtualBox

## Mục tiêu

Thêm một ổ cứng ảo vào máy ảo Windows, khởi tạo và định dạng ổ bằng Disk Management, sau đó kiểm tra ổ hoạt động bình thường. Qua bài lab này mình luyện kỹ năng quản lý ổ đĩa cơ bản mà một nhân viên IT Support thường gặp: ổ mới không hiển thị, chọn kiểu phân vùng, gán ký tự ổ, định dạng NTFS.

## Môi trường

- Phần mềm ảo hóa: Oracle VirtualBox, Guest Additions 7.2.22
- Hệ điều hành khách: Windows 10 Pro, Version 1909 (OS Build 18363.476), x64
- Cấu hình máy ảo: 4 GB RAM, 6 vCPU
- Ổ hệ thống: 30 GB, BIOS Legacy/MBR (phân vùng *System Reserved* 579 MB và `C:` 29,43 GB)
- Ghi chú về nguồn gốc: máy ảo được import từ image Windows dựng sẵn, không tự cài từ ISO trong bài này. Phần cài Windows từ ISO chính thức được ghi riêng ở Lab 1B.

## Các bước thực hiện

1. Chụp snapshot máy ảo trước khi thao tác (Machine → Take Snapshot) để có điểm quay lại nếu có sự cố.
2. Tắt hẳn máy ảo bằng Shut down trong Windows (không đóng cửa sổ VM).
3. Trong VirtualBox, vào Settings → Storage → Controller: SATA → bấm biểu tượng Add Hard Disk → Create → định dạng VDI → Dynamically allocated → dung lượng 5 GB.
4. Chọn ổ vừa tạo (`win10_1.vdi`) → Choose → OK, rồi khởi động lại máy ảo.
5. Trong Windows, mở Disk Management (chuột phải nút Start). Hộp thoại Initialize Disk hiện ra, chọn kiểu phân vùng **GPT** và bấm OK.
6. Chuột phải vào vùng Unallocated của ổ mới → New Simple Volume → giữ dung lượng tối đa → Assign the following drive letter: **E** → định dạng **NTFS**, Volume label `DuLieu`, bật Quick format → Finish.
7. Mở This PC, vào ổ `E:`, tạo file văn bản `test.txt` và lưu để kiểm tra ghi dữ liệu.

## Lỗi gặp phải và cách xử lý

### Lỗi 1: Thêm ổ xong nhưng This PC chỉ thấy một ổ

- **Triệu chứng:** đã gắn ổ 5 GB trong VirtualBox, nhưng trong This PC vẫn chỉ có ổ `C:` và ổ CD.
- **Nguyên nhân:** ổ mới chưa được khởi tạo (Initialize) và chưa được định dạng, nên Windows chưa gán ký tự ổ.
- **Cách xử lý:** vào Disk Management → Initialize Disk (GPT) → New Simple Volume để tạo và format ổ.
- **Cách kiểm tra lại:** Disk Management hiển thị `DuLieu (E:)`, This PC thấy ổ `E:`.

### Lỗi 2: Báo `The system cannot find the path specified` khi tạo volume

- **Triệu chứng:** ở bước Assign Drive Letter or Path của wizard New Simple Volume, Windows hiện hộp thoại báo lỗi không tìm thấy đường dẫn.
- **Nguyên nhân:** chọn nhầm tùy chọn *Mount in the following empty NTFS folder* và nhập `DuLieu` vào ô đường dẫn, trong khi thư mục đó không tồn tại.
- **Cách xử lý:** bấm OK tắt báo lỗi, chọn *Assign the following drive letter* (ký tự E), đặt nhãn ổ `DuLieu` ở bước Format Partition (không đặt ở bước này), chọn NTFS và hoàn tất wizard.
- **Cách kiểm tra lại:** volume được tạo thành công, hiển thị `DuLieu (E:)` trạng thái Healthy.

## Kết quả

- Disk Management hiển thị ổ `DuLieu (E:)`: 5,06 GB, hệ thống tệp NTFS, trạng thái Healthy.
- Tạo, mở và lưu được file `test.txt` trong ổ `E:`.
- Kiểu phân vùng ổ hệ thống: MBR (BIOS Mode: Legacy). Kiểu phân vùng ổ dữ liệu: \[điền kiểu phân vùng bạn thấy trong Disk 1 → Properties → Volumes → Partition style\].
- Device Manager: \[điền kết quả thực tế, ví dụ: không có thiết bị lỗi driver / thiết bị nào có dấu chấm than\].
- Windows Update: \[điền kết quả thực tế, kèm mã lỗi nếu có\].

## Điều rút ra

- Ổ cứng mới gắn vào Windows chưa hiện trong This PC cho đến khi được khởi tạo và định dạng.
- Nhãn ổ (Volume label) và ký tự ổ (Drive letter) là hai thứ khác nhau, được đặt ở hai bước khác nhau trong wizard.
- Luôn chụp snapshot trước khi thay đổi cấu hình máy ảo để có thể quay lại khi gặp lỗi.

## Hình ảnh đính kèm

Tên file gợi ý cho từng ảnh (khi đưa lên GitHub, chèn vào bài bằng cú pháp `![mô tả](images/ten-file.png)`):

1. `01-storage-them-o.png`: VirtualBox Storage có ổ mới `win10_1.vdi` (5,08 GB)
2. `02-disk-truoc-format.png`: Disk Management khi ổ mới còn Unallocated
3. `03-loi-mount-folder.png`: hộp thoại báo lỗi `The system cannot find the path specified`
4. `04-disk-sau-format.png`: Disk Management sau khi tạo `DuLieu (E:)`
5. `05-this-pc-o-E.png`: This PC có ổ `E:` và file `test.txt`
6. `06-winver.png` và `07-msinfo32.png`: phiên bản Windows, BIOS Mode, RAM
7. `08-device-manager.png` và `09-windows-update.png`: kết quả Device Manager và Windows Update
