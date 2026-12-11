# Kế hoạch triển khai Tuần 2

**Mục tiêu Tuần 2:** Triển khai các tính năng cốt lõi trên AWS Learner Lab (`us-east-1`) và kiểm thử độc lập từng thành phần.

## Các đầu việc dự kiến
1. **Amazon RDS (PostgreSQL):**
   - Khởi tạo RDS PostgreSQL (`db.t3.micro`, EBS `gp3` <= 100GB, bật mã hóa KMS) vào `DBSubnetGroup` và `RDSSecurityGroup`.
   - Chạy [`schema-week1.sql`](../week_1/database/schema-week1.sql) và [`seed-sample-data.sql`](../week_1/database/seed-sample-data.sql) thông qua máy chủ ứng dụng trong Public Subnet.
2. **Web Application (AWS Elastic Beanstalk):**
   - Xây dựng Backend API & giao diện Web với phân quyền RBAC (`HR` / `EMPLOYEE`), sử dụng `LabInstanceProfile`.
   - Hoàn thiện nghiệp vụ: quản lý nhân viên, chấm công, gửi/duyệt đơn nghỉ phép, cấu hình quy tắc lương (thuế TNCN, BHXH) và chạy bảng lương.
3. **AWS Lambda + Amazon S3 + Amazon SNS:**
   - Viết hàm Lambda (chạy ngoài VPC dưới quyền `LabRole`) sinh tệp phiếu lương PDF, lưu vào S3 Bucket (mã hóa `SSE-KMS`) và gửi thông báo email qua SNS Topic.
   - Kiểm thử từng thành phần kèm ảnh chụp kết quả chạy thử trong `week_2/evidence/`.
