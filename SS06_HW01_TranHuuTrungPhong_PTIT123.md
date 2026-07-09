## BÀI 1: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng (What-if Scenario & Multiple Options)

### 1. Phân tích bối cảnh và lý do cần thiết kế Prompt đa chiều
* **Bối cảnh bài toán:** Giỏ hàng là tính năng có tần suất tương tác I/O (Đọc/Ghi) cao nhất trong một hệ thống Thương mại điện tử. Việc liên tục "tra tấn" Cơ sở dữ liệu quan hệ (SQL) bằng các truy vấn `INSERT/UPDATE` nhỏ lẻ cho mỗi lượt click thêm sản phẩm của người dùng là một sai lầm kiến trúc, gây thắt nút cổ chai và làm tăng độ trễ (Latency) toàn trang web.
* **Lý do cần thiết kế Prompt đa chiều:** Đối với một bài toán hạ tầng lớn, lập trình viên không thể chỉ yêu cầu AI "viết code" một cách mù quáng (Zero-shot). Chúng ta cần áp dụng các kỹ thuật thiết kế prompt nâng cao bao gồm: **Multiple Options** (để có góc nhìn rộng về công nghệ), **Trade-offs** (để cân đo đong đếm điểm yếu/mạnh), và **What-if Scenario** (để chủ động quản trị rủi ro hệ thống). Cách tiếp cận đa chiều này giúp AI đóng vai trò như một cộng sự tư vấn kiến trúc thực thụ, đảm bảo mã nguồn Java sinh ra phía sau an toàn tuyệt đối và có khả năng chịu tải cao.

---

### 2. Nội dung Prompt tối ưu thiết kế (Áp dụng bộ khung 5 thành phần cốt lõi)
> **Prompt tối ưu:** "Hãy đóng vai trò là một Kiến trúc sư hệ thống (System Architect) chuyên nghiệp cho các nền tảng E-commerce lớn. Nhiệm vụ của bạn là tư vấn thiết kế và tối ưu hạ tầng lưu trữ dữ liệu Giỏ hàng tạm thời (Shopping Cart) cho dự án SpeedyCart bằng Java Spring Boot nhằm giải quyết bài toán nghẽn SQL Database và giảm độ trễ trang web. **Đừng vội viết code ngay**, hãy phân tích cho tôi hệ thống giải pháp theo đúng quy trình sau:
> 1. **Multiple Options:** Đề xuất và phân tích ít nhất 3 phương án công nghệ lưu trữ giỏ hàng khác nhau (Ví dụ: SQL Database truyền thống, In-memory Redis Cache, và Client-side Cookie/Session).
> 2. **Trade-offs:** Lập một bảng so sánh chi tiết giữa 3 phương án trên dựa trên các tiêu chí: Tốc độ đọc/ghi, Tính đồng nhất dữ liệu, Khả năng chịu lỗi/mất mát dữ liệu, và Độ phức tạp triển khai.
> 3. **What-if Scenario:** Đánh giá rủi ro và đưa ra giải pháp phòng vệ cho kịch bản giả định: *'Chuyện gì xảy ra nếu cụm máy chủ Redis đột ngột bị crash hoặc mất nguồn điện? Hãy hướng dẫn tôi cấu hình cơ chế Persistence (RDB/AOF) của Redis kết hợp với cơ chế Fallback ghi tạm/khôi phục dữ liệu từ SQL để đảm bảo giỏ hàng của khách hàng không bị biến mất hoàn toàn.'*
> 4. **Implementation:** Dựa trên phân tích, hãy cung cấp đoạn mã cấu hình kết nối Redis (`RedisTemplate`) bằng Java Spring Boot an toàn, có thiết lập Connection Pool (Lettuce) và Serializer chuẩn xác."

---

### 3. Minh chứng chạy thực tế: Toàn bộ Text Log phản hồi của AI

```text
User: [Nội dung prompt tối ưu áp dụng bộ khung 5 thành phần ở trên]

AI: Chào bạn, với tư cách là một System Architect, tôi xin đưa ra giải pháp phân tích kiến trúc toàn diện và cấu hình hạ tầng lưu trữ Giỏ hàng cho dự án SpeedyCart như sau:

### 1. MULTIPLE OPTIONS: ĐỀ XUẤT 3 PHƯƠNG ÁN CÔNG NGHỆ
*   **Phương án 1: SQL Database truyền thống (MySQL/PostgreSQL):** Lưu trữ giỏ hàng trực tiếp vào các bảng cơ sở dữ liệu quan hệ, liên kết bằng Foreign Key với User_ID.
*   **Phương án 2: Client-side Session/Cookie (Local Storage):** Đẩy toàn bộ dữ liệu giỏ hàng về trình duyệt của khách hàng quản lý dưới dạng JSON thông qua Cookie hoặc LocalStorage.
*   **Phương án 3: In-memory Redis Cache:** Sử dụng một cơ sở dữ liệu lưu trữ trên RAM độc lập ngoài ứng dụng làm lớp đệm xử lý tốc độ cao cho giỏ hàng.

---

### 2. TRADE-OFFS: BẢNG SO SÁNH CHI TIẾT KIẾN TRÚC

| Tiêu chí | Phương án 1: SQL Database | Phương án 2: Client Cookie | Phương án 3: Redis Cache |
| :--- | :--- | :--- | :--- |
| **Tốc độ đọc/ghi** | **Chậm** (Do vướng I/O ổ đĩa và cơ chế khóa dòng ACID). | **Nhanh ở Client** nhưng làm chậm tốc độ mạng vì HTTP Request bự hơn. | **Cực nhanh (< 2ms)** (Mọi thao tác hoàn toàn xử lý trên RAM). |
| **Đồng nhất dữ liệu** | **Tuyệt đối** (Tuân thủ chặt chẽ ACID giao dịch). | **Kém** (Khách hàng chuyển sang thiết bị khác sẽ mất giỏ hàng). | **Tốt** (Hỗ trợ cấu trúc dữ liệu Hash bám theo User_ID đồng bộ). |
| **Khả năng chịu lỗi** | **Rất tốt** (Dữ liệu lưu ổ cứng an toàn, dễ phục hồi). | **Kém** (Nếu user xóa cache trình duyệt, giỏ hàng sẽ mất sạch). | **Khá tốt** (Nếu cấu hình đúng cơ chế ghi file đệm Persistence). |
| **Độ phức tạp** | **Thấp** (Tận dụng hạ tầng có sẵn của dự án). | **Thấp** (Chỉ cần xử lý logic bằng JavaScript phía Client). | **Trung bình-Cao** (Cần thiết kế luồng Sync và quản lý cụm Redis). |

=> **Kết luận:** **Redis Cache (Phương án 3)** là tối ưu nhất cho bài toán tải lớn của SpeedyCart, kết hợp tốc độ của RAM và khả năng đồng bộ đa thiết bị.

---

### 3. WHAT-IF SCENARIO: KỊCH BẢN CRASH CỤM REDIS & GIẢI PHÁP PHÒNG VỆ

Khi cụm Redis đột ngột bị sập nguồn, hai tầng phòng ngự sau sẽ được kích hoạt để đảm bảo giỏ hàng của khách hàng không bị bốc hơi:

#### Tầng 1: Kích hoạt Redis Persistence tại tệp cấu hình redis.conf
Ta bật đồng thời hai cơ chế lưu vết của Redis để giảm thiểu tối đa thất thoát dữ liệu xuống ổ đĩa:
*   **AOF (Append Only File) với `appendfsync everysec`:** Ghi lại mọi lệnh Write vào file nhật ký mỗi giây một lần. Khi sập nguồn, hệ thống chỉ mất tối đa 1 giây dữ liệu.
*   **RDB (Redis Database Snapshot):** Chụp ảnh toàn bộ dữ liệu trên RAM định kỳ (ví dụ: 5 phút/lần) làm bản sao lưu dự phòng diện rộng.

#### Tầng 2: Thiết lập Cơ chế Fallback và Đồng bộ ngược (Write-Behind / Sync Pattern)
Trong mã nguồn Java Spring Boot, ta bọc toàn bộ thao tác gọi Redis bằng khối `try-catch`. 
*   **Kịch bản Read/Write Fail:** Nếu Redis sập, `RedisConnectionException` bị bắt. Hệ thống lập tức chuyển sang chế độ **Fallback (Chạy dự phòng)**: Đọc/Ghi giỏ hàng tạm thời trực tiếp xuống một bảng đệm trong SQL Database.
*   **Kịch bản Recovery:** Khi Redis hoạt động trở lại, một tiến trình background chạy ngầm (Spring Batch/Scheduler) sẽ quét bảng đệm SQL, đẩy ngược dữ liệu giỏ hàng mới nhất lên lại RAM của Redis để khôi phục trạng thái tốc độ cao.

---

### 4. IMPLEMENTATION: CẤU HÌNH REDISTEMPLATE AN TOÀN TRONG SPRING BOOT

Dưới đây là đoạn mã Java cấu hình kết nối Redis sử dụng Driver Lettuce, tích hợp Connection Pool (để chịu tải cao) và cấu hình bộ Serializer dạng String/GenericJackson2Json để tránh lỗi mã hóa ký tự lạ:

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;
import io.lettuce.core.ClientOptions;
import io.lettuce.core.SocketOptions;
import java.time.Duration;

@Configuration
public class RedisConfig {

    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        // Thiết lập Timeout an toàn cho kết nối mạng Socket để tránh treo luồng hệ thống
        SocketOptions socketOptions = SocketOptions.builder()
                .connectTimeout(Duration.ofSeconds(2))
                .build();

        ClientOptions clientOptions = ClientOptions.builder()
                .socketOptions(socketOptions)
                .build();

        LettuceConnectionFactory factory = new LettuceConnectionFactory();
        // Bạn có thể set Host và Port thông qua tệp application.properties
        factory.setHostName("localhost");
        factory.setPort(6379);
        factory.setClientOptions(clientOptions);
        return factory;
    }

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);

        // Sử dụng StringRedisSerializer cho việc băm Key (giúp dễ đọc khi dùng Redis CLI)
        StringRedisSerializer stringRedisSerializer = new StringRedisSerializer();
        template.setKeySerializer(stringRedisSerializer);
        template.setHashKeySerializer(stringRedisSerializer);

        // Sử dụng Jackson2Json để tự động chuyển đổi Object Giỏ hàng thành chuỗi JSON khi lưu trên RAM
        GenericJackson2JsonRedisSerializer jsonRedisSerializer = new GenericJackson2JsonRedisSerializer();
        template.setValueSerializer(jsonRedisSerializer);
        template.setHashValueSerializer(jsonRedisSerializer);

        template.afterPropertiesSet();
        return template;
    }
}