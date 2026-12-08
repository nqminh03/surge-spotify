# Spotify Surge Module

Module Surge cho ứng dụng **Spotify 9.2.6 trên iOS**.

## Cài đặt

Trong Surge, thêm module từ URL:

```text
https://raw.githubusercontent.com/nqminh03/surge-spotify/main/Spotify.module
```

Bật HTTPS Decryption và MITM cho các hostname `spclient.wg.spotify.com` và `*.spclient.spotify.com`, sau đó thoát hoàn toàn Spotify rồi mở lại.

## Thay đổi trong bản này

- Sửa `max-size=0` thành `max-size=-1` để Surge không bỏ qua script khi phản hồi protobuf vượt giới hạn bộ đệm.
- Dùng `requires-body=true` và `binary-body-mode=true` theo định dạng tài liệu Surge.
- Phần còn lại giữ theo module upstream `YuXilong/surge-modules`.

Hiệu quả trên từng phiên bản Spotify/iOS phụ thuộc endpoint và bộ nhớ đệm tài khoản; hãy kiểm tra log Surge để xác nhận script `spotify-proto` đã chạy.
