# **Phân Tích Chức Năng Trang Web Dịch Vụ Gaming**

![](./image2.png){width="3.2395833333333335in" height="5.34375in"}

## **1. TỔNG QUAN DỊCH VỤ**

### **Các Game Chính**

-   **League of Legends (LoL)**: Dịch vụ boost rank, duo queue

-   **Valorant**: Boost rank, coaching, account leveling

-   **Counter-Strike (CS:GO/CS2)**: Prime account, rank boost, skin
    > trading

-   **Teamfight Tactics (TFT)**: Rank boost, coaching

-   **LOL:Wild Rift**\
    > Còn có thể mở rộng ra sau này

### **Mô Hình Kinh Doanh**

-   **B2C**: Dịch vụ trực tiếp cho game thủ

## **2. CHỨC NĂNG CƠ BẢN**![](./image1.png){width="6.267716535433071in" height="3.2777777777777777in"}

### **2.1 Hệ Thống Quản Lý Tài Khoản Người Dùng**

#### **Đăng Ký & Đăng Nhập**

-   Đăng ký Đăng nhập bằng email/social media (ví dụ google, discord sẽ
    > phổ biến)

-   Xác thực tài khoản bằng hình thức gửi email xác nhận

-   Xác thực 2 lớp (2FA)

-   Quên mật khẩu với email recovery

-   Tích hợp thêm Cloudflare captcha cho đăng nhập đăng ký

#### **Profile Management**

-   Thông tin cá nhân (Tên, username, country, avatar, link discord,
    > ...)

-   Lịch sử đặt hàng và giao dịch

-   Thông báo

-   Số dư USD

-   Hạng member ( cash back 4% bronze member , 6% silver member , 8%
    > gold member, 10% platinum member, 15% diamond member )

#### 

#### **Hệ thống ví**

-   Lịch sử nạp tiền, giao dịch

-   Hoàn tiền dịch vụ vào ví theo % ( tuỳ thuộc vào mem )

-   Ví hiển thị và giao dịch USD

### **2.2 Danh Mục Dịch Vụ**

#### **ALL GAME**

#### **Cày Rank Solo (Nhận Tài Khoản)**

-   **Đầu vào**: Rank hiện tại, rank mục tiêu, server

-   **Tùy chọn**:

    -   Tốc độ ưu tiên (thường/nhanh/siêu nhanh)

    -   Chỉ chơi tướng cụ thể

    -   Stream trực tiếp quá trình cày

-   **Định giá**: Linh hoạt theo khoảng cách rank, server, nhu cầu

#### **Cày Rank Duo (Đôi Hàng)**

-   **Tính năng**:

    -   Giao tiếp trực tiếp (voice/chat)

    -   Hệ thống đặt lịch

    -   Chọn thợ cày theo lối chơi

#### **Định Hạng Mùa Mới (Placement)**

-   Định hạng tài khoản mới

-   Thiết lập tài khoản phụ

-   Chiến lược định hạng tối ưu

#### **Cày Win/LP Cụ Thể**

-   Số trận thắng nhất định

-   Điểm LP (League Points) mục tiêu

-   Tối ưu hóa nhảy bậc

#### **Dịch Vụ Coaching / tính theo tiếng** 

**Đối với từng game:**

**LOL:** võ đài , số trận win

**TFT:** Cặp đôi hoàn hảo , hyper roll ( chọn rank hiện tại và rank
target)

**LOL-Wild Rift**:

### **2.3 Hệ Thống Thanh Toán**

#### **Cổng Thanh Toán**

-   Sử dụng Stripe với đầy đủ tính năng thanh toán các nền tảng

-   Thanh toán bằng crypto (tiền ảo)

-   Thanh toán bằng số dư USD tài khoản

#### **Hệ Thống Định Giá**

-   Thuật toán định giá động

-   Giảm giá theo số lượng

-   Chương trình khách hàng thân thiết

-   Hệ thống giới thiệu bạn bè (giảm 5% cho đơn hàng tiếp theo của cả 2
    > bên) (mã giới thiệu)

### **2.4 Quản Lý Đơn Hàng**

#### **Vòng Đời Đơn Hàng**

1.  **Tạo đơn**: Chọn dịch vụ, tùy chỉnh

2.  **Thanh toán**: Giao dịch bảo mật

3.  **Phân công**: Tự động ghép thợ cày

4.  **Theo dõi**: Cập nhật tiến độ real-time

5.  **Hoàn thành**: Xác nhận giao hàng

6.  **Hậu mãi**: Đánh giá và hỗ trợ

#### **Theo Dõi Đơn Hàng**

-   Cập nhật tiến độ thời gian thực

-   Tích hợp lịch sử trận đấu

-   Ảnh chụp/video bằng chứng ( nếu khách yêu cầu , với các kèo up rank
    > solo )

## **3. CHỨC NĂNG NÂNG CAO**

### **3.1 Công Cụ Giao Tiếp Nâng Cao**

#### **Hệ Thống Chat Trực Tiếp**

-   Chat thời gian thực khách-thợ cày

-   Khả năng chia sẻ tệp

-   Hỗ trợ tin nhắn voice

-   Tính năng dịch tự động

#### **Stream Tiến Độ**

-   Stream gameplay trực tiếp

## **4. TÍNH NĂNG BỔ SUNG**

### **4.1 Tính Năng Cộng Đồng**

#### **Diễn Đàn/Trung Tâm Cộng Đồng**

-   Lấy thông tin review trên các nền tảng review nổi tiếng

-   Tin tức và cập nhật game

### **4.3 API & Tích Hợp**

#### **Tích Hợp API Game**

-   API Riot Games (LoL, Valorant, TFT)

-   API Steam (CS:GO)

-   Xác minh rank thời gian thực

-   Phân tích lịch sử trận đấu

#### **Tích Hợp Bên Thứ Ba**

-   Tích hợp Discord bot

-   Tích hợp stream Twitch

-   API mạng xã hội

### **Bổ sung :** shop acc thì cũng sẽ chọn game giống cày thuê , phần sau sẽ giống bên kia các ông tự thiết kế nhé

#### 
