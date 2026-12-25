# Báo cáo bài tập: Xây dựng ứng dụng Android bằng MIT App Inventor

| **Thông tin**   | **Nội dung**    |
|-----------------|-----------------|
| Họ và tên       | Nguyễn Hữu Doan |
| Mã số sinh viên | K235480106008   |
| Lớp             | K59KTP.K01      |
| Ngày thực hiện  | 18/12/2026      |
| Tên dự án       | GiaiPT          |

# MỤC LỤC

1\. Tìm hiểu về MIT App Inventor

2\. Bài toán và thiết kế ứng dụng

3\. Lập trình bằng Blocks

4\. Build file APK và mã QR

5\. Cài đặt và chạy ứng dụng

6\. Sử dụng ứng dụng và đánh giá kết quả

7\. Hướng dẫn người khác: vì sao công cụ này dễ dùng

8\. Kết luận

# 1. Tìm hiểu về MIT App Inventor

MIT App Inventor là công cụ làm ứng dụng di động ngay trên trình duyệt
bằng thao tác kéo thả, sử dụng miễn phí. Google khởi xướng công cụ này,
hiện MIT phát triển và duy trì. Người mới học có thể tự làm ứng dụng
Android mà không cần gõ mã.

Nguyên lý hoạt động: mỗi khối lệnh là một thao tác hoặc một giá trị.
Ghép các khối vào sự kiện (ví dụ bấm nút) để quy định ứng dụng làm gì.

| **Thành phần** | **Vai trò**                          |
|----------------|--------------------------------------|
| Designer       | Thiết kế giao diện và các màn hình   |
| Blocks         | Lập trình hành vi bằng khối lệnh     |
| Companion      | Chạy thử nhanh trên điện thoại       |
| Build          | Đóng gói ứng dụng thành file cài đặt |

Ưu điểm: dễ học, thấy kết quả nhanh, không cần cài môi trường lập trình
nặng. Hạn chế: khó làm ứng dụng lớn, tùy biến giao diện hạn chế, cần
Internet khi thiết kế.

# 2. Bài toán và thiết kế ứng dụng

Bài toán: nhập hai số a, b và giải phương trình bậc nhất ax + b = 0.

- Nếu nhập thiếu hoặc không phải số: yêu cầu nhập lại.

- Nếu a = 0 và b = 0: phương trình có vô số nghiệm.

- Nếu a = 0 và b khác 0: phương trình vô nghiệm.

- Nếu a khác 0: x = -b / a.

| **Màn hình** | **Nội dung**                     | **Thành phần**                           |
|--------------|----------------------------------|------------------------------------------|
| Screen1      | Giới thiệu bài toán              | lblDe, btnVaoGiai, btnTacGia             |
| TacGia       | Thông tin tác giả                | lblTen, lblMSSV, btnVe                   |
| GiaiToan     | Nhập dữ liệu, giải, hiện kết quả | lblHD, txtA, txtB, btnGiai, lblKQ, btnVe |

## Ảnh giao diện Designer

Screen1  <img width="315" height="450" alt="image" src="https://github.com/user-attachments/assets/fd8237f6-586d-4be7-9f88-f4ae04efb3e7" /> 

TacGia  <img width="315" height="450" alt="image" src="https://github.com/user-attachments/assets/14367793-dcde-4b9a-9c94-141c4386d3ba" />

GiaiToan <img width="315" height="450" alt="image" src="https://github.com/user-attachments/assets/27591f86-74d0-4c75-b74f-7b0473209e09" />
                                                       

# 3. Lập trình bằng Blocks

## Screen1

Hai nút mở màn hình GiaiToan và TacGia.
<img width="675" height="374" alt="image" src="https://github.com/user-attachments/assets/be795b8d-64f4-488a-b8c1-2294c8adcb1c" />


## TacGia

Nút Quay lại đóng màn hình để về trang chủ.

<img width="600" height="309" alt="image" src="https://github.com/user-attachments/assets/8e1e4532-cecd-4c04-9d7c-a6a88f2acacb" />


## GiaiToan

Khi bấm Giải, ứng dụng kiểm tra lần lượt các trường hợp rồi hiện kết quả
ở lblKQ. Nút Quay lại đóng màn hình.

<img width="945" height="589" alt="image" src="https://github.com/user-attachments/assets/630b6b8a-9ab5-45f5-a6d5-3f179cc2db4b" />


# 4. Build file APK và mã QR

1\. Mở dự án trên ai2.appinventor.mit.edu.

2\. Chọn Build → Android App (.apk).

3\. Đợi đến khi hiện mã QR và nút Download .apk now.

4\. Tải file APK về máy tính.

<img width="945" height="620" alt="image" src="https://github.com/user-attachments/assets/1bc6532e-a994-4d98-a014-bb8f27aae20a" />


File APK là bộ cài ứng dụng Android, dùng để cài lên điện thoại hoặc máy
ảo. Mã QR chứa đường dẫn tải APK, quét bằng điện thoại để tải và cài.
Theo thông báo của App Inventor, đường dẫn chỉ có hiệu lực trong 2 giờ.

# 5. Cài đặt và chạy ứng dụng

## 5.1. Trên máy ảo LDPlayer 9.1.63.0

1\. Mở LDPlayer.

2\. Kéo thả file APK vào cửa sổ máy ảo.

3\. Bấm biểu tượng GiaiPT để chạy.

<img width="945" height="538" alt="image" src="https://github.com/user-attachments/assets/a045fe4d-d983-4d94-a78e-d7053bbc9dd2" />

Ứng dụng đã cài trên LDPlayer

<img width="945" height="540" alt="image" src="https://github.com/user-attachments/assets/3e31eacc-e40c-435e-9ebd-9140262ba1a3" />


Trang chủ

<img width="945" height="534" alt="image" src="https://github.com/user-attachments/assets/bffdc714-0a4d-45cf-b88b-a555ab54de55" />


Thông tin tác giả

<img width="945" height="539" alt="image" src="https://github.com/user-attachments/assets/815ee359-5c37-490d-ad78-c92df2857ff1" />


Màn hình giải toán

## 5.2. Trên điện thoại Android thật

1\. Quét mã QR hoặc chép file APK sang điện thoại.

2\. Mở file APK, cho phép cài từ nguồn này nếu được hỏi.

3\. Bấm Cài đặt, rồi Mở.

Phần này chưa có ảnh minh họa.

# 6. Sử dụng ứng dụng và đánh giá kết quả

1\. Ở trang chủ, bấm Thông tin tác giả, xem rồi bấm Quay lại.

2\. Bấm Vào giải toán.

3\. Nhập a, b và bấm Giải.

| **a**   | **b** | Kết quả         |
|---------|-------|-----------------|
| 5       | 4     | x = -0.8        |
| 2       | -4    | x = 2           |
| 0       | 5     | Vô nghiệm       |
| 0       | 0     | Vô số nghiệm    |
| (trống) | 3     | Yêu cầu nhập đủ |

Ảnh minh họa trường hợp a = 5, b = 4:

<img width="945" height="539" alt="image" src="https://github.com/user-attachments/assets/f953d2f4-9db5-4a0c-9c6f-c9a9a7868cf6" />


Nhận xét: ứng dụng có đủ 3 màn hình; trường hợp a = 5, b = 4 cho kết quả
đúng. Hạn chế: giao diện còn đơn giản, mới giải phương trình bậc nhất.
Hướng cải thiện: trang trí giao diện, thêm giải phương trình bậc hai.

# 7. Hướng dẫn người khác: vì sao công cụ này dễ dùng

1\. Chỉ cần trình duyệt và tài khoản Google.

2\. Muốn có nút hay ô nhập thì kéo vào màn hình.

3\. Lập trình bằng cách ghép khối như xếp hình.

4\. Chạy thử được trên điện thoại hoặc máy ảo.

5\. Vài thao tác là có file APK.

# 8. Kết luận

Qua bài tập, em hiểu cách MIT App Inventor hoạt động, làm được ứng dụng
3 màn hình giải phương trình bậc nhất, build ra file APK và chạy trên
máy ảo LDPlayer.
