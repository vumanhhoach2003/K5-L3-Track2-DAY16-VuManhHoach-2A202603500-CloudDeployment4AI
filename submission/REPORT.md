# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Vũ Mạnh Hoạch · 2A202603500 |
| Cloud và cách triển khai | AWS · CLI (`aws/lab.sh`) |
| Tên lab và Region | `day16-2a202603500` · `ap-southeast-2` |
| Release, provider và model | `v1` · `gemini` · `gemini-3.1-flash-lite` |
| Image digest | `sha256:016edec7f3e100f7a14ed589cc1179af932f87adfa106f5a92b6aa589c4ba0a2` |

## Chuẩn bị và tạo secret

Học viên đã tạo cảnh báo ngân sách trước khi triển khai. Môi trường thực hành là Windows với Git Bash, Docker Desktop chạy Linux containers, AWS CLI `2.42.7`, Python `3.15.2` và Docker Buildx `v0.33.0-desktop.1`. Kết nối AWS được kiểm tra thành công bằng `aws sts get-caller-identity --profile day16`.

Kết quả kiểm tra cấu hình trước deploy:

```text
$ python3 app/read_key.py .env --settings
gemini gemini-3.1-flash-lite
$ python3 app/read_key.py .env >/dev/null && printf 'LLM key configured\n'
LLM key configured
```

Các biến chọn phạm vi triển khai:

```bash
export AWS_PROFILE=day16
export AWS_REGION=ap-southeast-2
export LAB_NAME=day16-2a202603500
export AWS_PAGER=""
```

`STUDENT_CIDR` được đặt theo public IPv4 của học viên với prefix `/32` trước khi deploy. API key được đọc từ `.env` và lưu vào Secrets Manager bằng:

```bash
export AWS_LLM_SECRET_ARN="$(./aws/lab.sh create-secret)"
```

Kết quả tạo secret đã trả về ARN trong `ap-southeast-2`, với tên `day16/day16-2a202603500/llm-api-key/gemini`. Không đưa key hoặc thông tin đăng nhập vào bản nộp.

## Deploy và kiểm chứng API

Lệnh triển khai:

```bash
./aws/lab.sh deploy v1
```

Bằng chứng terminal do học viên cung cấp:

```text
Successfully created/updated stack - day16-2a202603500
Deployed v1 (sha256:016edec7f3e100f7a14ed589cc1179af932f87adfa106f5a92b6aa589c4ba0a2). Run aws/lab.sh endpoint to get the task URL.
```

Lệnh kiểm chứng:

```bash
./aws/lab.sh verify
```

Kết quả terminal do học viên cung cấp:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "2f49019dc816476e8d302b4dac2511b8", "reply": "Theo ghi chú Day 16, các bước chính để triển khai chatbot trên AWS bao gồm:\n\n1.  **Lưu trữ hình ảnh:** Sử dụng **ECR** (Elastic Container Registry) để lưu trữ Docker image của chatbot.\n2.  **Lập lịch dịch vụ:** Sử dụng **ECS** (Elastic Container Service) để quản lý và lập lịch chạy dịch vụ.\n3.  **Cung cấp hạ tầng:** Sử dụng **Fargate** để cung cấp môi trường tính toán (compute) mà không cần quản lý máy chủ.\n4.  **Giám sát:** Sử dụng **CloudWatch** để thu thập và theo dõi logs từ chatbot."}
```

Kiểm chứng đạt `status: ok`, đúng release/provider/model và có phản hồi chatbot. Theo `app/smoke.py`, lệnh verify gọi `/healthz`, `/version` và `/chat`, kiểm tra health đạt và các trường release/provider/model của `/version` khớp `/chat`. Request cần đối chiếu trong CloudWatch: `2f49019dc816476e8d302b4dac2511b8`.

## Đối chiếu log

Lệnh lấy log CloudWatch trong Git Bash:

```bash
MSYS_NO_PATHCONV=1 ./aws/lab.sh logs
```

Dòng log do học viên cung cấp:

```text
2026-12-01T03:21:06.782000+00:00 ecs/chatbot/0d0ab094bbcc42e68f8c86d574f18ec0 INFO:     chat_ok request_id=2f49019dc816476e8d302b4dac2511b8 version=v1 latency_ms=4327 tool_calls=1
```

`request_id` khớp chính xác kết quả `DAY16_SMOKE`; release là `v1`, độ trễ `4327 ms`, số tool calls là `1`. Log cùng lượt gọi cũng ghi nhận `POST /chat HTTP/1.1` trả về `200 OK`.

## Danh tính, đường request và secret

- **Danh tính deploy:** Đăng nhập AWS Idea Launchpad qua GitHub, sau đó dùng `aws login --profile day16`. Đầu ra đăng nhập xác nhận phiên assumed role `AccountFullAccessRole`. AWS CLI dùng profile `day16` để gọi CloudFormation tạo hạ tầng lab. Không tạo IAM user riêng cho lượt chạy này.
- **Danh tính runtime:** Theo `aws/infra.yaml`, ECS dùng task execution role để kéo image từ ECR, ghi log lên CloudWatch và đọc đúng ARN secret của lab. Container không được gắn ECS task role vì mã ứng dụng chỉ gọi provider LLM bằng API key. Role triển khai và execution role có mục đích, phạm vi quyền khác nhau.
- **Đường request:** Máy học viên gọi HTTP tới public IPv4 của ECS Fargate task tại cổng `8080`. Task nằm trong public subnet của VPC có route qua Internet Gateway. Security group giới hạn inbound TCP `8080` theo IPv4 `/32` của học viên. Container tiếp tục gọi Gemini API bằng HTTPS qua cổng `443`; stdout/stderr được gửi tới CloudWatch qua driver `awslogs`.
- **Secret:** Học viên tự tạo secret `day16/day16-2a202603500/llm-api-key/gemini` trong AWS Secrets Manager tại `ap-southeast-2`, từ key trong `.env`. Task definition tham chiếu ARN secret qua trường `Secrets`. Khi task khởi động, ECS dùng execution role đọc secret và đưa key vào biến môi trường `LLM_API_KEY`; API key không được đưa vào báo cáo.

## Dọn tài nguyên

Sau khi lưu bằng chứng deploy, verify và log, học viên chạy:

```bash
MSYS_NO_PATHCONV=1 ./aws/lab.sh destroy
```

Kết quả terminal xác nhận thu hồi tài nguyên của lượt chạy:

```text
cleanup_ok lab=day16-2a202603500
```

Sau đó lên lịch xóa secret tự tạo:

```bash
aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN"
```

Kết quả terminal (mã tài khoản trong ARN đã được che khi đưa vào báo cáo):

```json
{
  "ARN": "arn:aws:secretsmanager:ap-southeast-2:<ACCOUNT_ID>:secret:day16/day16-2a202603500/llm-api-key/gemini-9mYi2d",
  "Name": "day16/day16-2a202603500/llm-api-key/gemini",
  "DeletionDate": "2026-12-31T10:27:00.861000+07:00"
}
```

Secret đã được lên lịch xóa vào ngày 31/12/2026, chưa phải xóa vĩnh viễn ngay tại thời điểm chạy lệnh. Bằng chứng `DeletionDate` được lưu theo yêu cầu nộp bài.

## Phần tự chọn hoặc lỗi còn gặp

Không thực hiện phần L4 tự chọn `v1 → v2 → v1`. Phần core đã có bằng chứng deploy, verify, đối chiếu log, giải thích quyền và cleanup.

Các lỗi đã gặp và cách xử lý:

| Lỗi | Cách xử lý và kết quả |
| --- | --- |
| Git Bash không tìm thấy công cụ, script cần tên `python3` | Bổ sung PATH cho Git Bash, AWS CLI, Docker và Windows System32; dùng hàm `python3` gọi Python trong `.venv` và export hàm cho script. Các lệnh kiểm tra sau đó chạy được. |
| AWS CLI không đọc được `file:///tmp/...` | Bổ sung hàm `aws_file_path` trong `aws/lab.sh` dùng `cygpath -m` khi có sẵn để chuyển đường dẫn file secret và template sang dạng Windows. Tạo secret và deploy sau đó thành công. |
| Docker báo `The stub received bad data.` khi lưu thông tin đăng nhập ECR | Dùng thư mục `DOCKER_CONFIG` tạm và giữ địa chỉ Docker Engine qua `DOCKER_HOST`; lần chạy lại đã build/push image và deploy thành công. |
| Git Bash có thể chuyển tên log group `/ecs/...` thành đường dẫn Windows | Chạy lệnh lấy log và cleanup với `MSYS_NO_PATHCONV=1`; đã lấy được log và nhận `cleanup_ok`. |
