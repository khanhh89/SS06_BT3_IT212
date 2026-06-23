# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process - Robustness & Logging)

## 1. Phân tích các lỗ hổng nghiêm trọng của đoạn code ban đầu
Đoạn code thô do lập trình viên tập sự viết là một thảm họa nếu chạy trên môi trường thực tế (Production), tiềm ẩn các lỗi "chí mạng" sau:
- **Nguy cơ NullPointerException (NPE) làm sập hệ thống:** Lệnh `inventoryRepository.findById().orElse(null)` sẽ trả về null nếu sản phẩm không tồn tại, dòng lệnh `product.getStock()` ngay sau đó sẽ ném ra NPE. Hệ thống không có bất kỳ rào cản kiểm tra đầu vào (validation) nào cho object `order` hay `order.getItems()`.
- **Lỗi nghiệp vụ nghiêm trọng (Âm kho):** Hệ thống trừ trực tiếp số lượng tồn kho mà không kiểm tra xem số lượng mua có vượt quá số lượng đang có thật hay không, dẫn đến việc bán hàng không có thực (âm kho).
- **Mất đồng bộ dữ liệu (Thiếu Transaction):** Lệnh thực hiện lưu số lượng kho xảy ra trước khi thanh toán. Nếu thanh toán qua cổng thất bại (ném lỗi rớt mạng, thẻ hết tiền...), chương trình bị văng lỗi nhưng dữ liệu kho đã bị trừ trong Database lại không được phục hồi (rollback). Khách hàng không mua được hàng nhưng kho vẫn báo mất sản phẩm.
- **Rủi ro mất tiền khách hàng:** Việc lưu đơn hàng (`orderRepository.save`) đặt ở cuối cùng. Nếu lệnh lưu đơn bị lỗi (VD: Database bị timeout), khách hàng đã bị trừ tiền qua Gateway nhưng hệ thống không có bằng chứng ghi nhận đơn hàng.
- **"Mù thông tin" do không có Logging:** Không thể truy vết (trace) lỗi hay giám sát trạng thái đơn hàng khi xảy ra sự cố trên môi trường Production do không tích hợp thư viện Log.

---

## 2. Chuỗi Prompt Cải tiến đầu ra nâng cao (Refinement Chain)

**Lượt 1: Vòng 1 (Robustness - Độ mạnh mẽ và An toàn)**
> Đoạn code `OrderPlacementService` hiện tại đang thiếu các cơ chế kiểm tra an toàn dữ liệu. 
> Yêu cầu bạn: 
> 1. Thêm kiểm tra đầu vào (input validation) cho `order` và danh sách items. Ném `IllegalArgumentException` nếu null hoặc rỗng.
> 2. Kiểm tra khi tìm `Product` trong CSDL. Nếu không tìm thấy, hoặc nếu số lượng mua lớn hơn số lượng tồn kho (`product.getStock() < item.getQuantity()`), hãy ném ra ngoại lệ `OutOfStockException`.
> 3. Bắt ngoại lệ phát sinh từ `paymentGateway.charge()`. Nếu thanh toán thất bại, chủ động ném ra ngoại lệ có định dạng `PaymentFailedException`.

**Lượt 2: Vòng 2 (Maintainability & Clean Code - Dễ bảo trì và Code sạch)**
> Đoạn code ở Vòng 1 đã an toàn hơn nhưng vẫn còn nguy cơ mất đồng bộ dữ liệu Database nếu xảy ra lỗi giữa chừng.
> Yêu cầu bạn refactor tiếp:
> 1. Áp dụng annotation `@Transactional(rollbackFor = Exception.class)` của Spring Boot cho hàm `placeOrder` để đảm bảo tính ACID (đặc biệt là tính nguyên tử - Atomicity). Đảm bảo nếu `PaymentFailedException` ném ra, hệ thống tự động rollback lại số lượng tồn kho trong DB.
> 2. Sử dụng Dependency Injection thông qua constructor (dùng annotation `@RequiredArgsConstructor` của thư viện Lombok để code gọn gàng hơn).
> 3. Tích hợp `@Slf4j` để ghi log. Hãy rải log chi tiết tại các bước xử lý (VD: `log.info` khi bắt đầu xử lý đơn, khi bắt đầu thanh toán; `log.error` khi kho hết hàng hoặc thanh toán lỗi).

**Lượt 3: Vòng 3 (Context-specific Tuning - Tối ưu ngữ cảnh & Kiểm thử)**
> Rất tốt! Bây giờ, hãy hoàn thiện chuẩn doanh nghiệp cuối cùng cho class trên.
> Yêu cầu bạn:
> 1. Thay đổi kiểu trả về của hàm `placeOrder` thành class `OrderPlacementResult` (chứa isSuccess, message, và transactionId).
> 2. Viết class JUnit 5 Test mang tên `OrderPlacementServiceTest`.
> 3. Sử dụng thư viện Mockito (các annotation `@Mock`, `@InjectMocks`) để mock các Repository và PaymentGateway.
> 4. Viết một test case xuất sắc: Mô phỏng kịch bản thanh toán thất bại (`paymentGateway.charge` throw Exception). Dùng `assertThrows` để xác minh `PaymentFailedException` được bắt, đồng thời verify (xác minh) rằng hàm `orderRepository.save` KHÔNG BAO GIỜ ĐƯỢC GỌI (`never()`).

---

## 3. Minh chứng chạy thực tế (Log phản hồi vòng cuối của AI)

*Tuyệt vời, đây là phiên bản mã nguồn đã qua 3 vòng tinh chỉnh (Refined), hoàn toàn đáp ứng tiêu chuẩn khắt khe của Enterprise Production. Bao gồm mã nguồn Service và file Unit Test:*

### Mã nguồn Java: `OrderPlacementService.java`

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    // DI thông qua constructor được sinh tự động bởi @RequiredArgsConstructor của Lombok
    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    /**
     * Quy trình xử lý đơn hàng bọc trong Transaction.
     * Bất kỳ Exception nào được ném ra đều khiến mọi thao tác DB (VD: trừ kho) bị Rollback hoàn toàn.
     */
    @Transactional(rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(Order order) {
        log.info("Bắt đầu quy trình xử lý đơn hàng cho khách hàng ID: {}", order != null ? order.getCustomerId() : "N/A");

        // Vòng 1: Validation dữ liệu đầu vào
        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            log.error("Dữ liệu đơn hàng đầu vào không hợp lệ (null hoặc trống).");
            throw new IllegalArgumentException("Order and Order Items must not be null or empty.");
        }

        // Vòng 1 & 2: Trừ kho với kiểm tra chặt chẽ
        log.info("Bắt đầu kiểm tra tồn kho cho {} mặt hàng...", order.getItems().size());
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> {
                        log.error("Không tìm thấy sản phẩm với ID: {}", item.getProductId());
                        return new OutOfStockException("Product not found with ID: " + item.getProductId());
                    });

            if (product.getStock() < item.getQuantity()) {
                log.error("Sản phẩm ID {} không đủ số lượng. Khách đặt: {}, Tồn kho: {}", 
                        item.getProductId(), item.getQuantity(), product.getStock());
                throw new OutOfStockException("Not enough stock for Product ID: " + item.getProductId());
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }

        // Vòng 2: Xử lý ngoại lệ Payment Gateway và Rollback
        log.info("Tiến hành gọi cổng thanh toán (Payment Gateway) với số tiền: {}", order.getTotalAmount());
        String transactionId;
        try {
            transactionId = paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
        } catch (Exception e) {
            log.error("Thanh toán thất bại cho khách hàng {}. Lỗi: {}. Đang kích hoạt Rollback Database...", 
                    order.getCustomerId(), e.getMessage());
            // Ngoại lệ này sẽ phá vỡ flow, ngăn code chạy tiếp và báo cho Spring biết phải Rollback số tồn kho
            throw new PaymentFailedException("Payment failed during order placement. Transaction aborted.", e);
        }

        // Vòng 1: Lưu đơn hàng ở bước cuối cùng
        log.info("Thanh toán thành công. Mã giao dịch: {}. Đang lưu đơn hàng...", transactionId);
        order.setPaymentTransactionId(transactionId);
        order.setStatus("COMPLETED");
        Order savedOrder = orderRepository.save(order);

        log.info("Xử lý đơn hàng hoàn tất. Order ID: {}", savedOrder.getId());
        
        // Vòng 3: Trả về Object chuẩn
        return new OrderPlacementResult(true, "Order placed successfully", transactionId);
    }
}
```

### Mã nguồn Test: `OrderPlacementServiceTest.java`

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Collections;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
public class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    // Inject tự động các Mock vào Service
    @InjectMocks
    private OrderPlacementService orderPlacementService;

    private Order sampleOrder;
    private OrderItem sampleItem;
    private Product sampleProduct;

    @BeforeEach
    void setUp() {
        sampleItem = new OrderItem();
        sampleItem.setProductId(1L);
        sampleItem.setQuantity(2);

        sampleOrder = new Order();
        sampleOrder.setCustomerId(999L);
        sampleOrder.setTotalAmount(new BigDecimal("1500.00"));
        sampleOrder.setItems(Collections.singletonList(sampleItem));

        sampleProduct = new Product();
        sampleProduct.setId(1L);
        sampleProduct.setStock(10); // Đủ số lượng
    }

    @Test
    void testPlaceOrder_PaymentFails_ShouldThrowExceptionAndNotSaveOrder() {
        // Arrange (Chuẩn bị)
        when(inventoryRepository.findById(1L)).thenReturn(Optional.of(sampleProduct));
        
        // Cấu hình mock: Khi gọi Gateway sẽ ném ra lỗi (Mô phỏng rớt mạng hoặc thẻ lỗi)
        when(paymentGateway.charge(999L, new BigDecimal("1500.00")))
                .thenThrow(new RuntimeException("Insufficient Funds"));

        // Act & Assert (Thực thi & Kiểm tra)
        PaymentFailedException thrown = assertThrows(PaymentFailedException.class, () -> {
            orderPlacementService.placeOrder(sampleOrder);
        });
        
        assertEquals("Payment failed during order placement. Transaction aborted.", thrown.getMessage());

        // Verify (Xác minh luồng gọi hàm)
        // 1. Kho có được lưu trữ thao tác trừ kho tạm thời không? (Có)
        verify(inventoryRepository, times(1)).save(sampleProduct);
        
        // 2. Gateway có được gọi không? (Có)
        verify(paymentGateway, times(1)).charge(999L, new BigDecimal("1500.00"));

        // 3. ĐIỀU QUAN TRỌNG NHẤT: Hàm lưu order tuyệt đối KHÔNG BAO GIỜ được gọi
        verify(orderRepository, never()).save(any(Order.class));
        
        // Lưu ý: Tính năng Rollback của @Transactional thuộc về Spring Framework, 
        // Mockito chỉ chịu trách nhiệm kiểm tra luồng method call đã chặn việc lưu trữ đơn hàng.
    }
}
```
