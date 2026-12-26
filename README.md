# Fandom Chat Studio

Tạo ảnh đoạn chat giả cho fandom, truyện chat và roleplay ngay trên trình duyệt. Gõ tin nhắn, chọn giao diện, rồi xuất ảnh 1080×1920.

## Xem trước

<!-- Dán link video GitHub vào đúng dòng dưới, thay cho dòng này -->
[▶ Xem video](./web%20app%20preview.mp4)

## Tính năng

- **14 giao diện:** Joylada, Fake Chat, Messenger, Telegram, Zalo, Discord, iMessage, WhatsApp, Instagram, LINE, KakaoTalk, Honkai Impact 3rd, Genshin Impact, Honkai: Star Rail.
- **Hai chế độ:** *Cơ bản* để gõ và sửa tin ngay trên khung chat, *Chuyên nghiệp* để viết cả đoạn chat bằng kịch bản.
- **Nhiều kiểu tin:** ảnh, video, sticker, GIF, tin thoại, cuộc gọi, file, vị trí, danh bạ, link, bình chọn, trả lời, cảm xúc, trạng thái gửi.
- **Nhiều màn hình:** thêm, tách hoặc tự chia màn khi tin bị tràn.
- **Xuất ảnh:** tải từng ảnh hoặc gộp một file ZIP, chọn được màn cần xuất.
- **Tự động lưu** trong trình duyệt, hoàn tác và làm lại.
- **Giao diện tiếng Việt và tiếng Anh.**

## Cách dùng

Không cần cài đặt hay build. Tải repo về rồi mở `index.html` bằng trình duyệt.

Một số tính năng đọc file trong thư mục `asset/` (ví dụ bộ nhân vật HI3, Genshin, HSR) nên cần chạy qua máy chủ cục bộ:

```bash
python -m http.server 8000
```

Sau đó mở <http://localhost:8000>.

Một số thư viện và font được tải từ CDN, nên cần có mạng.

## Cú pháp kịch bản

```text
[Hôm nay 09:00]
[Nam]: Hôm nay họp lúc 14:00 nhé!
[Tôi]: [reply: 1] Dạ em nhớ rồi [seen: Nam]
[Linh]: **In đậm**, _in nghiêng_, @Nam [react: 👍]
[Linh]: [sticker: 🦊]
[Nam]: [poll: Đi đâu? | 12 | Lẩu - 5 | Nướng - 7]
===
[Tôi]: Sang màn hình mới
```

## Cấu trúc

```text
index.html      Toàn bộ ứng dụng
asset/          Favicon, font và bộ nhân vật
web app preview.mp4   Video giới thiệu
```

## Lưu ý

Công cụ dành cho sáng tác và giải trí. Đừng dùng để giả mạo người thật, lừa đảo hay bôi nhọ. Tên, logo, nhân vật và font của các ứng dụng và trò chơi thuộc về chủ sở hữu tương ứng; dự án này không liên kết với họ.
