<p align="center"><img src="images/banner-vi.png" alt="Cloud OpenClaw Management"></p>

# Showcase: Cloud OpenClaw Management

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Chạy cổng AI OpenClaw trên VPS của bạn, không cần Docker, quản trị qua API.

Tải về: [PowerPoint](cloud-server-open-claw-management-vi.pptx) · [PDF](cloud-server-open-claw-management-vi.pdf)

## Đỡ được những việc gì

| Trước đây | Với dự án này |
| --- | --- |
| Cài lần lượt Node, OpenClaw, proxy và tường lửa | Một lệnh kèm tên miền của bạn |
| Chứng chỉ lỗi mà không rõ vì sao | Có phần kiểm tra DNS, cổng và đơn vị cấp chứng chỉ |
| Sửa tệp JSON qua SSH chỉ để đổi mô hình | Gọi API để đổi nhà cung cấp, khoá, agent và kênh |

## Gồm những gì

<img src="images/features-vi.png" alt="Cài bằng một lệnh; API quản trị; Nhà cung cấp AI; Nhiều agent; Kênh chat; Đăng nhập ChatGPT">

## Một yêu cầu đi qua đâu

<img src="images/flow-vi.png" alt="Người dùng → Caddy → Gateway → Nhà cung cấp">

## Kho gồm những gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| install.sh, installv2.sh | Trình cài đặt cho VPS mới |
| bootstrap.sh | Script chạy lần khởi động đầu |
| management-api/ | Máy chủ Node.js ở cổng 9998 |
| config/ | Mẫu nhà cung cấp và kênh |
| docs/, Architecture.md | Hướng dẫn, phần lớn bằng tiếng Việt, và ghi chú thiết kế |
| postman_collection.json | Các yêu cầu API cho Postman |
| version.json | Phiên bản của phần quản trị |

## Dựng một máy chủ

1. Trỏ bản ghi DNS của tên miền về VPS
2. Chạy install.sh với --domain
3. Mở liên kết ghép thiết bị mà script in ra
4. Chọn nhà cung cấp và đặt khoá API

```bash
# on your VPS, as root
curl -fsSLO https://raw.githubusercontent.com/hitechcloudvn/\
cloud-server-open-claw-management/main/install.sh
bash install.sh --domain claw.example.com

# afterwards
systemctl status openclaw caddy openclaw-mgmt
curl -H "Authorization: Bearer $MGMT_KEY" \
  http://localhost:9998/api/status
```

## Xem trước các điểm này

- **Cổng quản trị dùng HTTP.** Chỉ mở cổng 9998 cho địa chỉ của bạn, hoặc đi qua VPN
- **Token nằm trong liên kết.** Đừng chia sẻ liên kết ghép thiết bị vì có gateway token
- **Giấy phép phi thương mại.** Dùng thương mại phải được đồng ý bằng văn bản
- **OpenClaw thay đổi nhanh.** Đọc hướng dẫn cập nhật trước khi nâng cấp máy đang chạy

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](cloud-server-open-claw-management-vi.pdf)
