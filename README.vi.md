# Magpie

[English](README.md) · [简体中文](README.zh-CN.md) · **Tiếng Việt**

Magpie tập hợp các gói AI và khóa API bạn đang dùng để chia sẻ giữa nhiều công cụ lập trình. Ví dụ, bạn có thể dùng gói ChatGPT Pro với Claude Code hoặc gói Claude Max với Codex. Khi một tài khoản hết hạn mức, Magpie có thể chuyển sang lựa chọn dự phòng theo cấu hình của bạn.

**[Trang chủ](https://usemagpie.ai)** · **[Tải Magpie](https://usemagpie.ai/#get)** · **[Hướng dẫn](https://usemagpie.ai/docs/start)** · **[Plugin](https://github.com/magpie-community/plugins)**

## Bắt đầu

1. Tải Magpie cho hệ điều hành của bạn từ [trang tải xuống](https://usemagpie.ai/#get).
2. Mở **Providers → Add provider**. Chọn nhà cung cấp, rồi nhập khóa API hoặc đăng nhập bằng gói đăng ký được hỗ trợ.
3. Mở **Agents** và chọn model cho công cụ bạn muốn dùng. Bắt đầu phiên mới để sử dụng model vừa chọn.

Magpie hiển thị các agent đã cài trên máy. Những công cụ cho phép cấu hình địa chỉ API cũng có thể kết nối qua gateway của Magpie. Xem [ghi chú thiết lập từng agent](docs/reference.md#notes-on-some-agents).

## Giao diện tiếng Việt

Nhánh [`vietnamese`](https://github.com/luh3o/magpie/tree/vietnamese) bổ sung tiếng Việt cho giao diện Magpie và các plugin đi kèm. Trong bản được build từ nhánh này, mở **Cài đặt → Ngôn ngữ → Tiếng Việt**.

Đề xuất đưa tiếng Việt vào bản chính thức đang được theo dõi tại [Issue #10614](https://github.com/yetone/magpie/issues/10614).

## Magpie làm được gì?

- **Dùng chung tài khoản và model.** Quản lý nhà cung cấp, gói đăng ký và khóa API ở một nơi, rồi chọn model cho từng agent.
- **Định tuyến và dự phòng.** Tạo nhóm định tuyến để chọn model theo nhu cầu và cấu hình lựa chọn dự phòng.
- **Che dữ liệu nhạy cảm.** Khi bật tính năng này, Magpie có thể thay dữ liệu nhạy cảm bằng giá trị thay thế trước khi gửi yêu cầu. Xem [cơ chế che dữ liệu](README.md#privacy-masking).
- **Theo dõi mức sử dụng và chi phí.** Xem hoạt động theo agent, model và nhà cung cấp.
- **Mở rộng qua plugin.** Dùng plugin của cộng đồng hoặc viết plugin riêng. Xem [hướng dẫn plugin](https://usemagpie.ai/docs/plugins).
- **Dùng từ nhiều máy.** Kết nối với Magpie trên máy khác để dùng chung nhà cung cấp và nhóm định tuyến. Xem [hướng dẫn kết nối từ xa](https://usemagpie.ai/docs/remote).

## Tài liệu và cộng đồng

- [Tài liệu tham khảo](docs/reference.md) về agent, nhà cung cấp, gateway và lệnh CLI
- [Định tuyến theo mục đích](https://usemagpie.ai/docs/intent) cho từng lượt yêu cầu
- [Chạy Magpie bằng Docker](https://usemagpie.ai/docs/docker) trên máy chủ hoặc NAS
- [Quyền riêng tư](README.md#privacy) và cách kiểm soát dữ liệu thống kê
- [Discord](https://discord.gg/vGSnD3ZKQF) và [GitHub Issues](https://github.com/yetone/magpie/issues)

Magpie được phát hành theo [giấy phép MIT](LICENSE).
