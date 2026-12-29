# CostFlow (CF)

Phần mềm mua hàng, phê duyệt, kho và chi phí F&B cho khách sạn. Kho này chỉ chứa bộ cài đã đóng gói.
*Hotel purchasing, approval, stock and F&B cost software. This repository holds installers only.*

Debian 12, 13 hoặc Ubuntu 22.04, 24.04, x86_64, chạy bằng root / *run as root*:

```bash
# Cài hoặc nâng cấp / install or upgrade
curl -fsSL https://github.com/langtupt/costflow-release/releases/latest/download/cai-dat.sh | bash

# Gỡ, giữ lại một bản sao lưu cuối trong /root / remove, keeping one last backup in /root
curl -fsSL https://github.com/langtupt/costflow-release/releases/latest/download/go-bo.sh | bash -s -- --yes
```

Gói có chữ ký; bộ cài kiểm chữ ký trước khi cài. / *Packages are signed and verified before installing.*

## App Android

Tải trên điện thoại / *download on your phone*: [CostFlow-1.2.2.apk](https://github.com/langtupt/costflow-release/releases/download/v1.2.2/CostFlow-1.2.2.apk)

Android 7.0 trở lên. Mở file vừa tải, cho phép cài từ nguồn này, rồi đăng nhập bằng địa chỉ máy chủ, tên và mật khẩu như trên trang web.
*Android 7.0 or later. Open the file, allow installing from this source, then sign in with the server address, user name and password you use on the web.*
