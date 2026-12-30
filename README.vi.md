<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="Cloud OpenClaw Management: Chạy cổng AI OpenClaw trên VPS của bạn, không cần Docker, quản trị qua API"></p>

# Cloud OpenClaw Management

[English](README.md) · **Tiếng Việt**

Trình cài đặt và API quản trị cho [OpenClaw](https://github.com/openclaw/openclaw). Script cài Node.js 24, OpenClaw, Caddy, tường lửa và fail2ban rồi chạy chúng dưới dạng dịch vụ systemd. Sau đó bạn đổi nhà cung cấp, khoá, agent và kênh chat qua REST API ở cổng 9998, hoặc chạy lệnh OpenClaw trong terminal trên web.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/cloud-server-open-claw-management-vi.pptx), [PDF](docs/presentation/cloud-server-open-claw-management-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Gồm những gì: Cài bằng một lệnh; API quản trị; Nhà cung cấp AI; Nhiều agent; Kênh chat; Đăng nhập ChatGPT"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Người dùng → Caddy → Gateway → Nhà cung cấp"></p>

## Cài đặt

Bạn cần một VPS có quyền root và một tên miền đã trỏ DNS về VPS đó.

```bash
curl -fsSL https://raw.githubusercontent.com/hitechcloudvn/cloud-server-open-claw-management/main/install.sh | \
  bash -s -- --domain claw.example.com
```

| Tuỳ chọn | Ý nghĩa |
|---|---|
| `--domain` | Tên miền trỏ về VPS, dùng để bật HTTPS |
| `--email` | Địa chỉ nhận thông báo về chứng chỉ |
| `--mgmt-key` | Khoá của API quản trị, bỏ trống thì tạo ngẫu nhiên |

Khi xong, script in ra liên kết ghép thiết bị, địa chỉ API quản trị và khoá. Liên kết này duyệt trình duyệt đang mở nó, vì vậy đừng gửi cho người khác.

## Chọn mô hình

```bash
MGMT_KEY=$(grep OPENCLAW_MGMT_API_KEY /opt/openclaw/.env | cut -d= -f2)
API=http://localhost:9998

curl -X PUT -H "Authorization: Bearer $MGMT_KEY" -H "Content-Type: application/json" \
  -d '{"provider":"deepseek","apiKey":"sk-..."}' $API/api/config/api-key

curl -X PUT -H "Authorization: Bearer $MGMT_KEY" -H "Content-Type: application/json" \
  -d '{"provider":"deepseek","model":"deepseek/deepseek-chat"}' $API/api/config/provider
```

`/api/providers` liệt kê 22 nhà cung cấp mà API biết sẵn. Với dịch vụ khác có địa chỉ tương thích OpenAI, dùng `/api/config/custom-provider`. Muốn dùng tài khoản ChatGPT, bắt đầu ở `/api/config/chatgpt-oauth/start`.

## Agent và kênh chat

- `/api/channels/:name` nối `telegram`, `discord`, `slack` hoặc `zalo`.
- `/api/agents` tạo agent có mô hình và khoá riêng.
- `/api/bindings` quyết định agent nào trả lời ở kênh nào.

## Vận hành

```bash
systemctl status openclaw caddy openclaw-mgmt
journalctl -u openclaw -f
systemctl restart openclaw

curl -X POST -H "Authorization: Bearer $MGMT_KEY" $API/api/upgrade      # OpenClaw
curl -X POST -H "Authorization: Bearer $MGMT_KEY" $API/api/self-update  # management API
```

OpenClaw đọc cấu hình từ `/opt/openclaw/config/openclaw.json`. Token và tên miền nằm ở `/opt/openclaw/.env`. Terminal trên web ở địa chỉ `/terminal`.

## Kiến trúc

```text
Internet
  |-- :80, :443 -- Caddy
  |                  |-- /login, /api/auth/*  -> management API :9998
  |                  '-- everything else      -> OpenClaw gateway :18789
  '-- :9998 ------ management API
```

| Dịch vụ | Chương trình | Cổng |
|---|---|---|
| `openclaw` | OpenClaw từ npm | 18789 |
| `caddy` | Caddy | 80, 443 |
| `openclaw-mgmt` | `node server.js` | 9998 |

Xem thêm [Architecture.md](Architecture.md).

## Bảo mật

- Khoá dài 64 ký tự hex và được che trong câu trả lời của API.
- Tường lửa mở SSH, 80, 443 và 9998; fail2ban theo dõi đăng nhập lặp lại.
- Đăng nhập sai mười lần thì địa chỉ bị khoá 15 phút.
- Mỗi thiết bị phải được duyệt trước khi dùng gateway.
- Cổng 9998 dùng HTTP thường. Hãy giới hạn cho địa chỉ tin cậy.

## Tài liệu

| Tài liệu | Nội dung |
|---|---|
| [Bắt đầu nhanh](docs/quickstart.md) | Cài lần đầu |
| [Quản lý VPS](docs/quan-ly-vps.md) | Công việc hằng ngày |
| [Cấu hình](docs/cau-hinh.md) | Toàn bộ thiết lập |
| [Mẫu cấu hình](docs/huong-dan-config-template.md) | Dùng các mẫu JSON |
| [Tra cứu nhà cung cấp](docs/bang-tra-cuu-provider-config.md) | Bảng thông số từng nhà cung cấp |
| [Kênh nhắn tin](docs/kenh-nhan-tin.md) | Telegram, Discord, Slack, Zalo |
| [Terminal](docs/terminal-integration.md) | Terminal trên web |
| [Cập nhật](docs/update-guide.md) | Nâng cấp |
| [API](docs/api-reference.md) | Yêu cầu và câu trả lời |
| [Reference](docs/REFERENCE.md) | Bản tổng hợp bằng tiếng Anh |

Nhập [postman_collection.json](postman_collection.json) vào Postman để thử API.

## Phát triển

API quản trị là một máy chủ Node.js trong `management-api/`. CI kiểm tra cú pháp các tệp JavaScript và shell, và kiểm tra mọi tệp JSON hợp lệ. Chưa có kiểm thử tự động cho toàn bộ quá trình cài đặt.

## Giấy phép

Mã nguồn công khai cho mục đích phi thương mại theo Pho Tue Non-Commercial Use License v1.0, xem [LICENSE](LICENSE). Dùng cho mục đích thương mại phải được đồng ý bằng văn bản. OpenClaw là dự án riêng với giấy phép riêng.

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md)
