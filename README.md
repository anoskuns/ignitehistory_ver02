# 📜 IGNITE HISTORY
**Boardgame Cờ Tỷ Phú Thời Gian Thực (Phygital Boardgame)**
> Current Version: v2.0.0 | Release Date: 25.08.2026
---
**Đây là đường link trò chơi đã được deloy Webapp**

Link Admin WebApp: https://ignitehistory-ver02.vercel.app/admin 

Link Player  WebApp: https://ignitehistory-ver02.vercel.app/ 

## 🌟 1. Giới Thiệu Tổng Quan
**Ignite History** là dự án boardgame mang tính đột phá, kết hợp hoàn hảo giữa bàn cờ vật lý (Physical) và ứng dụng kỹ thuật số thời gian thực (Digital)
Trọng tâm của trò chơi là loại bỏ hoàn toàn việc tính toán tiền giấy thủ công. Thay vào đó, người chơi sử dụng Smartphone để quản lý tài sản, thực hiện giao dịch và chinh phục các thử thách lịch sử ngẫu nhiên, biến việc học trở nên kịch tính và hiện đại hơn bao giờ hết.

![Broucher tổng quan dự án Ignite History](./src/assets/Broucher.png)

## 📦 2. Thành Phần Bộ Game (Dụng Cụ)

* **Bàn cờ vật lý:** Bàn cờ 40 ô trải qua 4 thời kỳ lịch sử, được in chất lượng cao trên giấy khổ A3.
* **Ống đựng bàn cờ:** Ống giấy Kraft cứng cáp (kích thước Phi 50-80, chiều dài tùy chọn 35cm hoặc 45cm).
* **Hộp thẻ bài:** Hộp nhỏ đựng bộ "Thẻ Vận Mệnh / Chiếu Chỉ" và hệ thống thẻ địa bạ.
* **Phụ kiện:** 4 quân cờ đại diện cho người chơi và 2 viên xúc xắc.
* **Hệ thống Quản trò (Triều Đình):** 1 laptop mở Web-App đóng vai trò máy chủ điều phối luật chơi.
* **Thiết bị người chơi:** Điện thoại thông minh (smartphone) có kết nối mạng để đăng nhập vào phòng chơi chung.

![Bàn cờ Ignite History](./src/assets/ban_co.png)

## ⚙️ 3. Hướng Dẫn Thiết Lập (Setup)
1. **Chuẩn bị vật lý:** Trải bàn cờ ra bàn phẳng. Mỗi người chơi chọn 1 quân cờ đặt ở ô Bắt đầu. Đặt bộ Thẻ Vận Mệnh vào đúng vị trí trên bàn.
2. **Thiết lập Triều Đình (Quản trò):** Quản trò mở laptop, truy cập vào trang Admin, bấm tạo phòng và thiết lập thời gian chơi (VD: 30 phút).
3. **Người chơi tham gia:** Quản trò cung cấp Mã Phòng (hoặc mã QR). Người chơi dùng smartphone quét mã, đăng nhập và tự động nhận vốn khởi điểm hiển thị trên điện thoại. 
4. **Quản trò bấm "Bắt Đầu"** trên hệ thống để khởi động đồng hồ đếm ngược.

![Giao diện trang Admin khi tạo phòng chơi](./src/assets/Giao_dien_quan_tro.png)

![Giao diện Player](./src/assets/giao_dien_player.png)

## 🚀 4. Cơ Chế Trò Chơi Cốt Lõi (Gameplay)
Lối chơi diễn ra theo lượt. Tới lượt của mình, người chơi đổ 2 xúc xắc vật lý và di chuyển quân cờ tương ứng. Tùy vào ô dừng lại, người chơi sẽ thao tác trực tiếp trên điện thoại.

### 📜 Cơ chế "Dâng Sớ" & Mua Đất / Nâng Cấp
1. Khi dừng chân ở một địa danh trống hoặc muốn nâng cấp đất của mình, người chơi chọn địa danh trên App và bấm **"Trình Sớ"**.
2. Lệnh được gửi thẳng lên màn hình Triều Đình (Laptop). Quản trò kiểm tra tính hợp lệ và ấn **"Duyệt"**.

### 🧠 Thử Thách Lịch Sử Ngẫu Nhiên
Ngay khi sớ được quản trò duyệt, một câu hỏi lịch sử ngẫu nhiên sẽ tự động xuất hiện trên màn hình điện thoại người chơi:
* **Trả lời ĐÚNG:** Giao dịch thành công, hệ thống tự trừ tiền và cấp đất.
* **Trả lời SAI:** Giao dịch thất bại, hệ thống tự động trừ phạt **10 Quan**. Ngay sau đó, một khung **"Bổ sung kiến thức"** sẽ hiện ra giải thích đáp án lịch sử chính xác.

### 💸 Giao Dịch & Sự Kiện Tự Động
* **Không tiền mặt:** Mọi giao dịch chuyển tiền cho người chơi khác hay bán tài sản đều được cập nhật số dư "Quan" ngay lập tức.
* **Siêu Thuế (15%):** Nếu dẫm vào ô Thuế, Triều Đình sẽ thao tác kích hoạt nút thu thuế, hệ thống tự động trừ 15% tổng tiền mặt của người chơi đó.
* **An Trí (Đi đày):** Nếu bị đi đày, Triều đình sẽ ấn nút "Đóng băng" tài khoản, giao diện app của người chơi sẽ bị hóa xám cho đến khi được thả.

## 🏆 5. Điều Kiện Phá Sản & Chiến Thắng
* **Phá Sản:** Khi số tiền Quan <= 0 và người chơi đã dùng tính năng "Thanh lý tài sản" (bán đứt, hạ cấp nhà) mà vẫn không đủ trả nợ.
* **Chiến Thắng:** Khi đồng hồ đếm ngược kết thúc, người có **Tổng Tài Sản** lớn nhất trên hệ thống sẽ là người giành chiến thắng.

## 👥 6. Đội ngũ phát triển
Gồm 6 thành viên:

| Thành viên | Vai trò |
|---|---|
| **Trương Hoài Đức** | Project Leader / Tech & App Development |
| **Ừng Ngọc Yến** | Physical Board & Element Design |
| **Phạm Thiên Gia Yên** | Game Card Design |
| **Cao Thanh Danh** | Game Card Design |
| **Bùi Huỳnh Nhi** | Physical Board & Element Design |
| **Nguyễn Minh Thư** | Game Card Design |

> Mỗi thành viên cùng đóng góp vào quá trình **thiết kế, phát triển và hoàn thiện Ignite History**

## 📜 7. Bản quyền & Giấy phép

**Ignite History** là sản phẩm được phát triển bởi nhóm sinh viên Trường Đại học Khoa học tự nhiên - ĐHQG HCM, trong khuôn khổ môn học **Nhập môn Công nghệ Giáo dục (CNGD)**.

Mã nguồn của dự án được công khai với mục đích **học tập, nghiên cứu và tham khảo**. Mọi người được phép sử dụng, tìm hiểu, chỉnh sửa và phát triển dựa trên mã nguồn cho các mục đích giáo dục phi thương mại.

Việc sử dụng lại **ý tưởng, thiết kế, nội dung trò chơi, hình ảnh, tài nguyên hoặc sản phẩm** của nhóm cho mục đích thương mại cần có sự đồng ý của nhóm phát triển.

> © 2026 **Ignite History Team**. All Rights Reserved.
