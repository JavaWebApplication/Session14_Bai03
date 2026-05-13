Phần 1: Báo cáo phân tích và thiết kế giải pháp
1. Phân tích bài toán (I/O)
Dữ liệu đầu vào (Input):

productId: ID của sản phẩm iPhone 15.

buyQuantity: Số lượng khách muốn mua (thường là 1).

userId: Định danh khách hàng thực hiện lệnh mua.

Kết quả mong đợi (Output):

Thành công: Tạo bản ghi trong bảng Orders, giảm stock của Product tương ứng, trả về thông báo thành công.

Thất bại: Trả về thông báo "Hết hàng" hoặc "Hệ thống đang bận" nếu xảy ra tranh chấp hoặc hết tồn kho thực tế.

2. Đề xuất giải pháp: Pessimistic Write Lock (Khóa bi quan)
Để xử lý hàng nghìn người cùng nhấn mua một lúc, mình đề xuất sử dụng Pessimistic Write Lock (tương đương câu lệnh SELECT ... FOR UPDATE trong SQL).

Tại sao chọn giải pháp này? * Trong đợt Flash Sale, tỷ lệ tranh chấp (contention) cực kỳ cao. Nếu dùng Optimistic Lock (@Version), hàng nghìn giao dịch sẽ bị thất bại liên tục và bắt người dùng thử lại, gây trải nghiệm cực kỳ tệ.

Pessimistic Lock sẽ "khóa" dòng dữ liệu iPhone 15 ngay khi người đầu tiên đọc nó. Những người đến sau phải xếp hàng chờ người trước hoàn thành giao dịch (Commit/Rollback). Điều này đảm bảo không bao giờ có chuyện 2 người cùng đọc thấy stock = 1 cùng lúc.

3. Thiết kế các bước thực hiện
Bắt đầu Transaction.

Truy vấn Product bằng ID kèm theo chế độ khóa PESSIMISTIC_WRITE.

Kiểm tra điều kiện: Nếu product.getStock() < buyQuantity thì ném ngoại lệ "Hết hàng" và Rollback.

Thực hiện trừ kho: product.setStock(current - buyQuantity).

Tạo đơn hàng mới trong bảng Orders.

Commit Transaction: Lúc này khóa mới được giải phóng cho người tiếp theo vào mua.

Phần 2: Triển khai và chống lỗi (Source code)

package re.ems.service;

import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.hibernate.Transaction;
import org.hibernate.LockMode;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import re.ems.model.Product;
import re.ems.model.Order;

@Service
public class FlashSaleService {

    @Autowired
    private SessionFactory sessionFactory;

    public String placeOrder(Long productId, int quantity, Long userId) {
        Session session = sessionFactory.openSession();
        Transaction transaction = null;

        try {
            transaction = session.beginTransaction();

            // 1. Đọc dữ liệu kèm theo KHÓA (Pessimistic Write Lock)
            // Tương đương: SELECT * FROM products WHERE id = ? FOR UPDATE
            Product product = session.get(Product.class, productId, LockMode.PESSIMISTIC_WRITE);

            if (product == null) {
                throw new Exception("Sản phẩm không tồn tại!");
            }

            // 2. Kiểm tra tồn kho ngay trong vùng khóa
            if (product.getStock() < quantity) {
                throw new Exception("Hết hàng! Rất tiếc, iPhone 15 đã được bán hết.");
            }

            // 3. Cập nhật kho hàng
            product.setStock(product.getStock() - quantity);
            session.update(product);

            // 4. Tạo đơn hàng (Mockup đơn giản)
            Order order = new Order();
            order.setProductId(productId);
            order.setUserId(userId);
            order.setQuantity(quantity);
            order.setStatus("SUCCESS");
            session.save(order);

            // 5. Chốt giao dịch và giải phóng khóa
            transaction.commit();
            return "Chúc mừng! Bạn đã đặt hàng iPhone 15 thành công.";

        } catch (org.hibernate.PessimisticLockException e) {
            // Xử lý khi có quá nhiều người đợi khóa dẫn đến timeout
            if (transaction != null) transaction.rollback();
            return "Hệ thống đang bận do lượng truy cập quá lớn, vui lòng thử lại sau giây lát!";

        } catch (Exception e) {
            // Xử lý các lỗi logic nghiệp vụ (Hết hàng, ID sai...)
            if (transaction != null) transaction.rollback();
            return "Thông báo: " + e.getMessage();

        } finally {
            session.close();
        }
    }
}