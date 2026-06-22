1. Nội dung Prompt sau khi tối ưu.
   Hãy đóng vai trò là một Principal System Architect và Java Expert chuyên nghiệp, có kinh nghiệm xử lý các hệ thống High Concurrency phục vụ hàng triệu người dùng.
   Tôi đang thiết kế một Notification Service để gửi thông báo (Email và SMS) cho khoảng 1 triệu người dùng khi có sự kiện khuyến mãi lớn xảy ra. Nếu xử lý đồng bộ (Synchronous), hệ thống chắc chắn sẽ bị nghẽn mạch và dính lỗi Timeout. Tôi cần một giải pháp xử lý bất đồng bộ (Asynchronous processing) chạy trên nền tảng Spring Boot.
   Yêu cầu nhiệm vụ (Áp dụng 3 kỹ thuật nâng cao):
   Multiple Options (Đề xuất phương án): Hãy phân tích và đề xuất ít nhất 3 phương án kiến trúc khác nhau để giải quyết bài toán xử lý bất đồng bộ này (ví dụ: Sử dụng @Async thuần của Spring, sử dụng Message Queue như RabbitMQ/Kafka, hoặc sử dụng Redis Pub/Sub, ...).
   Trade-offs (Đánh giá đánh đổi): Thiết lập một bảng so sánh chi tiết giữa các phương án trên dựa theo các tiêu chí: Độ phức tạp triển khai, Khả năng chịu tải (Scalability), Tính toàn vẹn dữ liệu (Data Resiliency - mất tin nhắn khi crash hệ thống), và Chi phí vận hành.
   Phân tích giả định (What-if Scenario): Hãy phân tích rủi ro hệ thống bằng cách trả lời kịch bản sau: "Giả sử tại thời điểm Flash Sale, hệ thống nhận cùng lúc 1 triệu request yêu cầu gửi thông báo, chuyện gì sẽ xảy ra với từng phương án? Hệ thống có bị sập nguồn (OOM - Out of Memory) hay nghẽn nghẹt cổ chai ở đâu không? Làm thế nào để kiểm soát lưu lượng (Throttling / Rate Limiting)?"
   Đầu ra mong muốn: > - Bảng so sánh trade-off giữa các giải pháp.
2. Đoạn mã nguồn Java hoặc bảng so sánh giải pháp kiến trúc do AI sinh ra (nằm trong khối code markdown).
   Chào bạn, với tư cách là một Principal System Architect, tôi đã từng xử lý nhiều hệ thống High Concurrency đối mặt với các đỉnh tải đột biến (Traffic Spikes). Việc bạn chủ động chuyển đổi từ xử lý đồng bộ sang bất đồng bộ cho bài toán 1 triệu thông báo là hoàn toàn chính xác.

   Ở quy mô 1 triệu người dùng đồng thời, ranh giới giữa việc hệ thống chạy trơn tru và việc sập toàn bộ cụm dịch vụ là rất mong manh. Dưới đây là phân tích kiến trúc chuyên sâu dựa trên 3 kỹ thuật bạn yêu cầu.

   ***

   ## 1. Multiple Options: Đề Xuất Các Phương Án Kiến Trúc

   Để giải quyết bài toán xử lý bất đồng bộ này trong hệ sinh thái Spring Boot, chúng ta có 3 hướng tiếp cận chính từ mức độ tích hợp nội bộ đến việc sử dụng hạ tầng phân tán bên ngoài:

   ### Phương án 1: Spring `@Async` phối hợp với In-Memory `ThreadPoolTaskExecutor`
   - **Cơ chế:** Khi có request, Spring Boot sẽ không xử lý ngay trên luồng nhận request (Tomcat thread) mà đóng gói task đó lại và đẩy vào một `BlockingQueue` nằm trong bộ nhớ RAM của chính ứng dụng. Các luồng worker trong `ThreadPool` sẽ lấy task ra và gọi dịch vụ gửi Email/SMS của bên thứ ba.

   ### Phương án 2: Kiến trúc hướng sự kiện với Message Queue (RabbitMQ / Apache Kafka)
   - **Cơ chế:** Khi sự kiện khuyến mãi kích hoạt, dịch vụ chính (Producer) chỉ làm một nhiệm vụ duy nhất là sinh ra các tin nhắn thông báo rồi đẩy cực nhanh vào Message Queue. Một hoặc nhiều cụm dịch vụ thông báo độc lập (Consumers/Workers) sẽ đăng ký lắng nghe và kéo các tin nhắn này về xử lý theo năng lực của chúng.

   ### Phương án 3: Lưu trữ đệm và phân phối qua Redis (Redis Queue / Streams)
   - **Cơ chế:** Tận dụng cấu trúc dữ liệu của Redis (như `List` dùng lệnh `LPUSH/BRPOP` hoặc Redis `Streams`). Hệ thống sử dụng tốc độ ghi cực cao trên RAM của Redis để làm vùng đệm tạm thời cho 1 triệu bản ghi, sau đó các luồng Worker Spring Boot sẽ liên tục đọc dữ liệu từ Redis để xử lý.

   ***

   ## 2. Trade-offs: Bảng So Sánh Đánh Đổi Giữa Các Giải Pháp

   Không có kiến trúc nào là hoàn hảo, chỉ có kiến trúc phù hợp nhất với nguồn lực và bài toán của doanh nghiệp tại một thời điểm.

   | Tiêu chí                                    | Phương án 1: Spring `@Async` (In-Memory)                                                                                                                      | Phương án 2: Message Queue (RabbitMQ / Kafka)                                                                                                             | Phương án 3: Redis Queue / Streams                                                                                                         |
   | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
   | **Độ phức tạp triển khai**                  | **Cực kỳ thấp**. Chỉ cần thêm annotation cấu hình trực tiếp trong code Spring Boot.                                                                           | **Cao**. Cần thiết kế, cài đặt, giám sát và duy trì một cụm Cluster độc lập bên ngoài.                                                                    | **Trung bình**. Thường các hệ thống đều có sẵn Redis cho Cache, chỉ cần khai thác thêm tính năng Queue.                                    |
   | **Khả năng chịu tải (Scalability)**         | **Kém**. Chỉ mở rộng theo chiều dọc (Scale-up) phần cứng của Node đó. Không thể chia sẻ hàng đợi sang Node khác.                                              | **Tuyệt vời**. Có thể mở rộng theo chiều ngang (Scale-out). Tăng số lượng Worker Node vô hạn để tiêu thụ tin nhắn nhanh hơn.                              | **Tốt**. Tốc độ đọc/ghi In-memory của Redis cực cao, đáp ứng tốt cho ngưỡng vài triệu request.                                             |
   | **Tính toàn vẹn dữ liệu (Data Resiliency)** | **Rất nguy hiểm**. Toàn bộ 1 triệu task nằm trên RAM của JVM. Nếu server crash, mất điện hoặc bị restart giữa chừng, **100% dữ liệu chưa xử lý sẽ mất sạch**. | **Tuyệt đối**. Hỗ trợ cơ chế ghi xuống đĩa cứng (Persistence) và xác nhận xử lý thành công (Message Acknowledgement). Server sập, bật lại vẫn còn nguyên. | **Khá**. Phụ thuộc vào cấu hình lưu đĩa (AOF/RDB) của Redis. Vẫn có rủi ro mất một lượng nhỏ data nếu Redis sập đúng lúc chưa kịp ghi đĩa. |
   | **Chi phí vận hành**                        | **0 USD**. Không tốn thêm chi phí bản quyền, hạ tầng hay đội ngũ DevOps quản lý hệ thống trung gian.                                                          | **Cao**. Tốn tài nguyên phần cứng lớn cho Cluster và đòi hỏi kỹ sư có chuyên môn sâu để vận hành ổn định.                                                 | **Thấp - Trung bình**. Tận dụng hạ tầng có sẵn, ít tốn tài nguyên quản lý hơn so với Kafka/RabbitMQ.                                       |

   ***

   ## 3. Phân Tích Giả Định (What-if Scenario) khi 1 Triệu Request Đổ Vào Cùng Lúc

   Hãy tưởng tượng đồng hồ điểm đúng giờ Flash Sale, 1 triệu yêu cầu đẩy thông báo đồng loạt kích hoạt. Chuyện gì sẽ xảy ra?

   ### Kịch bản với Phương án 1 (Spring `@Async`) $\rightarrow$ **Nguy cơ sập nguồn (OOM) cao nhất**
   - **Vấn đề:** Mặc định, nếu bạn cấu hình kích thước của `LinkedBlockingQueue` trong `ThreadPoolTaskExecutor` là `Integer.MAX_VALUE`, 1 triệu Object đại diện cho 1 triệu task sẽ được khởi tạo và nhồi nhét vào RAM của JVM. Điều này sẽ ngay lập tức vắt kiệt bộ nhớ Heap, dẫn đến lỗi **`java.lang.OutOfMemoryError (OOM)`**, khiến toàn bộ ứng dụng Spring Boot bị chết đứng (Crash).
   - **Điểm nghẽn cổ chai:** Nếu bạn cấu hình giới hạn queue (ví dụ tối đa 10,000) và chọn chiến lược từ chối (`AbortPolicy`), hệ thống sẽ ném ngoại lệ `RejectedExecutionException` ra màn hình, khiến hơn 900,000 người dùng còn lại bị lỗi hệ thống ngay lập tức.

   ### Kịch bản với Phương án 3 (Redis) $\rightarrow$ **Nghẽn băng thông mạng hoặc bộ nhớ Redis**
   - **Vấn đề:** 1 triệu request đẩy vào Redis rất nhanh nhờ kiến trúc Single-thread tối ưu ghi RAM của Redis. Tuy nhiên, nếu kích thước của mỗi message thông báo quá lớn (ví dụ chứa toàn bộ chuỗi HTML email), bộ nhớ RAM của Redis sẽ tăng vọt đột biến.
   - **Điểm nghẽn cổ chai:** Nằm ở băng thông mạng (Network Bandwidth) giữa Server Spring Boot và Server Redis. Việc dồn dập đẩy 1 triệu bản ghi qua kết nối TCP có thể làm nghẽn I/O mạng của Redis Node, làm chậm các tác vụ đọc Cache khác của toàn hệ thống.

   ### Kịch bản với Phương án 2 (Message Queue - Kafka/RabbitMQ) $\rightarrow$ **Kiến trúc an toàn nhất**
   - **Vấn đề:** 1 triệu request sẽ được đẩy thẳng vào hàng đợi. Broker (Kafka/RabbitMQ) hoạt động như một **bể chứa giảm áp (Buffer)** khổng lồ. Nó sẽ ghi tuần tự các message này xuống đĩa cứng rất nhanh và giữ chúng ở trạng thái chờ.
   - **Điểm nghẽn cổ chai:** Hệ thống Spring Boot (Consumer) sẽ hoàn toàn không bị ảnh hưởng về bộ nhớ. Điểm nghẽn duy nhất ở đây là **"Tốc độ xử lý của bên thứ ba"**. Các API gửi SMS/Email của nhà mạng thường giới hạn tốc độ (ví dụ: tối đa 500 SMS/giây). Nếu các Worker phía sau cố tình kéo tin nhắn về quá nhanh và gọi API dồn dập, bạn sẽ bị bên thứ ba từ chối dịch vụ (Rate Limited) hoặc phải nhận hóa đơn chi phí khổng lồ.

   ***

   ## 4. Giải Pháp Kiểm Soát Lưu Lượng (Throttling / Rate Limiting) Khuyến Nghị

   Để hệ thống xử lý 1 triệu thông báo này hoạt động ổn định và an toàn, tôi kiến nghị giải pháp áp dụng **Phương án 2 (Message Queue)** kết hợp với chiến lược điều tiết lưu lượng **Consumer-driven Throttling**:
   1. **Cấu hình `Prefetch Count` (RabbitMQ) hoặc `Max Poll Records` (Kafka):** Không cho phép các Worker Spring Boot kéo quá nhiều tin nhắn về RAM cùng một lúc. Ví dụ, thiết lập `Prefetch Count = 20`. Mỗi Thread trong Worker chỉ được xử lý tối đa 20 tin nhắn, khi nào xử lý xong và gửi lệnh `ACK` về cho Queue thì mới được lấy tiếp 20 tin nhắn khác.
   2. **Áp dụng Thuật toán Token Bucket / Leaky Bucket tại Worker:** Sử dụng các thư viện như `Bucket4j` hoặc `Guava RateLimiter` ngay tại lớp Consumer để giới hạn chính xác số lượng cuộc gọi API gửi SMS/Email ra bên ngoài (ví dụ: cấu hình cố định chỉ cho phép gửi tối đa 200 Email/giây trên toàn cụm hệ thống). Dù Queue có chứa 1 triệu hay 10 triệu tin nhắn, hệ thống vẫn sẽ từ tốn xử lý một cách bền bỉ mà không bao giờ bị dính lỗi nghẽn mạch hay quá tải tài nguyên.
