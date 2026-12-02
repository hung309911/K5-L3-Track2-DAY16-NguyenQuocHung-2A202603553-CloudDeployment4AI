# Báo cáo Day 16 · Triển khai chatbot trên AWS

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Nguyễn Quốc Hưng · 2A202603553 |
| Cloud và cách triển khai | AWS · CLI với CloudFormation và ECS Fargate |
| Tên lab và Region | day16-2a202603553 · ap-southeast-2 (Sydney) |
| Release, provider và model | v1 · gemini · gemini-3.1-flash-lite |
| Image digest | `sha256:a324b853d2c06a5ca83188a65a796c486a5c887bd501f0fed925de8f1ff24c67` |

## Deploy và kiểm chứng API

AWS CLI dùng Region Sydney được cấp cho dự án AWS. Một máy EC2 `t3.small` tạm thời build Dockerfile từ commit `4a66d2247ec11c25d653e1136895816472dc5510` và push image Linux AMD64 lên ECR. CloudFormation triển khai release `v1` theo image digest trên. Lệnh `./aws/lab.sh verify` kiểm tra `/healthz`, `/version` rồi gửi câu hỏi mẫu đến `/chat`.

~~~text
Deployed v1 (sha256:a324b853d2c06a5ca83188a65a796c486a5c887bd501f0fed925de8f1ff24c67). Run aws/lab.sh endpoint to get the task URL.
{"service": "chatbot", "status": "ACTIVE", "running": 1, "desired": 1, "launchType": "FARGATE"}
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "ef2758c3cee349eda30172630d3b7242", "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud (AWS hoặc GCP) nhìn chung bao gồm các bước chính sau:\n\n1.  **Lưu trữ Image:** Đẩy Docker image của chatbot lên dịch vụ container registry (AWS ECR hoặc Google Artifact Registry).\n2.  **Triển khai (Deployment):** Thiết lập dịch vụ để chạy container:\n    *   Trên **AWS**: Sử dụng ECS (Elastic Container Service) với Fargate để chạy dịch vụ.\n    *   Trên **GCP**: Sử dụng Cloud Run để phục vụ container.\n3.  **Giám sát:** Cấu hình để hệ thống ghi log về CloudWatch (AWS) hoặc Cloud Logging (GCP).\n\n*Lưu ý:* Khi triển khai, bạn cần quản lý các biến môi trường và bí mật (như API key) một cách an toàn thông qua các công cụ chuyên dụng của từng nền tảng (như AWS Secrets Manager hoặc Secret Manager của GCP) thay vì để trực tiếp trong code."}
~~~

## Đối chiếu log

Dòng CloudWatch trong nhóm log `/ecs/day16-2a202603553` có cùng `request_id` và release `v1` với kết quả `DAY16_SMOKE`. Log ghi `tool_calls=2`.

~~~text
chat_ok request_id=ef2758c3cee349eda30172630d3b7242 version=v1 latency_ms=2869 tool_calls=2
~~~

## Danh tính, đường request và secret

AWS CLI dùng profile `day16` với phiên tạm thời của IAM role `AccountFullAccessRole` để triển khai và dọn lab. Máy EC2 dùng một IAM role riêng để đẩy image vào kho ECR của lab.

ECS dùng task execution role để kéo image từ ECR, ghi log vào CloudWatch và đọc secret chứa Gemini API key trong Secrets Manager. ECS đưa giá trị secret vào biến môi trường `LLM_API_KEY` khi khởi động task. Container dùng key này khi gọi Gemini API qua HTTPS.

Máy cá nhân gửi request HTTP tới cổng 8080 trên IPv4 công khai của task Fargate. Security group chỉ cho phép IPv4 của máy gọi qua quy tắc `/32`. Chatbot trả về câu trả lời và `request_id`. Cùng mã đó xuất hiện trong log CloudWatch của container.

## Dọn tài nguyên

Tên lab đã dọn là `day16-2a202603553`. Sau khi image lên ECR, hai lệnh đầu thu hồi máy build EC2 cùng các tài nguyên riêng của nó. Lệnh thứ ba thu hồi stack chatbot và kho ECR. Lệnh cuối lên lịch xóa secret.

~~~bash
aws cloudformation delete-stack --region ap-southeast-2 --stack-name day16-2a202603553-image
aws cloudformation wait stack-delete-complete --region ap-southeast-2 --stack-name day16-2a202603553-image
./aws/lab.sh destroy
aws secretsmanager delete-secret --region ap-southeast-2 --secret-id "$AWS_LLM_SECRET_ARN"
~~~

~~~text
cleanup_ok lab=day16-2a202603553
builder_cleanup_ok stack=day16-2a202603553-image
{"Name": "day16/day16-2a202603553/llm-api-key/gemini", "DeletionDate": "2027-01-01T11:09:19.631000+07:00"}
~~~

Kiểm tra lại sau khi dọn cho thấy cả hai stack và kho ECR đã được thu hồi. Secrets Manager ghi thời điểm xóa đã lên lịch.
