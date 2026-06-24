1. Promt
[VAI TRÒ]Hãy đóng vai trò Senior Spring Boot Architect và Technical Trainer có kinh nghiệm xây dựng các hệ thống E-Commerce xử lý hàng triệu giao dịch mỗi ngày.
[MỤC TIÊU]
-Tôi chưa từng sử dụng Spring WebClient (Spring WebFlux)
-Hãy giúp tôi hiểu từ nền tảng đến nâng cao về cách gọi API bất đồng bộ (Asynchronous / Non-blocking) để đồng bộ đơn hàng sang hệ thống vận chuyển bên thứ ba.
-Sau khi giải thích xong, hãy sinh mã nguồn Java Spring Boot hoàn chỉnh theo chuẩn Production.
[NGỮ CẢNH]
Sau khi đơn hàng được tạo thành công trên hệ thống SpeedyCart, hệ thống cần gửi dữ liệu đơn hàng sang API của đối tác vận chuyển.
Tech Lead yêu cầu:
* Không được làm chậm request của người dùng.
* Không được chặn luồng xử lý chính.
* Phải sử dụng WebClient thay cho RestTemplate.
* Hệ thống cần chịu được tải lớn.

[RÀNG BUỘC]
Không được trả lời ngắn gọn.
Hãy trình bày theo đúng 4 phần dưới đây.

PHẦN 1 - LEVEL-BASED EXPLANATION
Giải thích WebClient ở 2 cấp độ.
CẤP ĐỘ 1 - NGƯỜI MỚI BẮT ĐẦU
CẤP ĐỘ 2 - SENIOR DEVELOPER


PHẦN 2 - COMPARATIVE ANALYSIS
Lập bảng so sánh chi tiết:
RestTemplate vs WebClient
Các tiêu chí:
* Mô hình xử lý
* Blocking / Non-blocking
* Số lượng Thread sử dụng
* Mức tiêu thụ RAM
* Độ trễ
* Throughput
* Khả năng Scale
* Hiệu quả khi xử lý 10.000 request đồng thời
* Độ phức tạp lập trình
* Trường hợp sử dụng phù hợp

PHẦN 3 - PRACTICAL EXAMPLES

Viết class:DeliveryIntegrationService
Sử dụng:
* Spring Boot 3
* Java 17
* Spring WebFlux
* Lombok @Slf4j

PHẦN 4 - BEST PRACTICES
Liệt kê tối thiểu 10 Best Practices khi sử dụng WebClient trong môi trường Production.
Bao gồm:
* Timeout
* Retry
* Circuit Breaker
* Logging
* Monitoring
* Connection Pooling
* Error Handling
* Observability
* Metrics
* Security

- AI trả về:
  PHẦN 1 – Giải thích đa cấp độ
  Cấp độ 1 – Người mới bắt đầu

Ví dụ nhà hàng:

RestTemplate (Blocking)

Bạn vào nhà hàng.

Gọi món.
↓
Ngồi đợi đầu bếp nấu.
↓
Không làm gì khác.
↓
Nhận món.

Trong thời gian chờ:

Thread bị khóa.

WebClient (Non-blocking)

Gọi món.
↓
Nhận số thứ tự.
↓
Đi làm việc khác.
↓
Nhà hàng gọi khi món xong.

Trong thời gian chờ:

Thread được giải phóng.

=> Hệ thống phục vụ được nhiều khách hơn.

Cấp độ 2 – Senior Developer

WebClient dựa trên:

Reactive Streams
Reactor Netty
Event Loop

Luồng xử lý:

Request
↓
Event Loop
↓
Non-blocking IO
↓
Mono<Response>
↓
Subscriber

Ưu điểm:

Ít Thread
Ít Context Switch
RAM thấp
Throughput cao
PHẦN 2 – So sánh
Tiêu chí	RestTemplate	WebClient
Mô hình	Synchronous	Reactive
Blocking	Có	Không
Thread	1 request = 1 thread	Event Loop
RAM	Cao	Thấp
Throughput	Trung bình	Rất cao
Scale	Hạn chế	Tốt
10.000 Request	Dễ cạn Thread Pool	Hoạt động tốt
Độ trễ	Cao	Thấp
Connection	Giới hạn	Hiệu quả hơn
Tương lai Spring	Deprecated dần	Khuyến nghị
Kịch bản 10.000 Request

RestTemplate:

10.000 Request
↓
10.000 Thread chờ IO
↓
RAM tăng mạnh
↓
CPU Context Switching tăng
↓
Latency tăng

WebClient:

10.000 Request
↓
Một số ít Event Loop Thread
↓
Non-blocking
↓
Throughput cao
PHẦN 3 – DeliveryIntegrationService
@Slf4j
@Service
@RequiredArgsConstructor
public class DeliveryIntegrationService {

    private final WebClient webClient;

    public Mono<Void> sendOrder(OrderDto order) {

        log.info(
            "Sending order {} to shipping partner",
            order.getOrderId()
        );

        return webClient.post()
                .uri("/api/orders")
                .bodyValue(order)
                .retrieve()
                .bodyToMono(Void.class)

                .timeout(Duration.ofSeconds(5))

                .retryWhen(
                    Retry.backoff(3, Duration.ofSeconds(1))
                         .filter(this::isRetryable)
                         .doBeforeRetry(retry ->
                             log.error(
                               "Retry attempt {}",
                               retry.totalRetries() + 1
                             )
                         )
                )

                .doOnSuccess(v ->
                    log.info(
                      "Order {} sent successfully",
                      order.getOrderId()
                    )
                )

                .onErrorMap(ex -> {

                    log.error(
                        "Delivery integration failed",
                        ex
                    );

                    return new DeliveryIntegrationException(
                            "Unable to send order",
                            ex
                    );
                });
    }

    private boolean isRetryable(Throwable ex) {

        return ex instanceof TimeoutException
            || ex instanceof ConnectException;
    }
}
WebClient Configuration
@Configuration
public class WebClientConfig {

    @Bean
    public WebClient shippingWebClient() {

        HttpClient httpClient =
                HttpClient.create()
                        .option(
                            ChannelOption.CONNECT_TIMEOUT_MILLIS,
                            5000
                        )
                        .responseTimeout(
                            Duration.ofSeconds(5)
                        );

        return WebClient.builder()
                .baseUrl(
                    "https://shipping-partner"
                )
                .clientConnector(
                    new ReactorClientHttpConnector(
                        httpClient
                    )
                )
                .build();
    }
}

