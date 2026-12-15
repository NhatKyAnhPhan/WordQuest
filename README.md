<div align="center">
  <p align="center">
  <a href="https://github.com/NhatKyAnhPhan/WordQuest/releases/download/v1.2.0/WordQuest.apk">
    <img src="docs/screenshots/nuttai.svg" alt="Tải WordQuest APK cho Android" width="310">
  </a>
</p>
  <h1>WordQuest</h1>
  <p><strong>Chơi một ván, nhặt thêm một từ.</strong></p>
  <p>Trò chơi đoán từ tiếng Anh kết hợp sổ từ vựng, luyện dịch và ôn tập mỗi ngày.</p>

  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-7-3178C6?logo=typescript&logoColor=white" alt="TypeScript 7" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/Capacitor-7-119EFF?logo=capacitor&logoColor=white" alt="Capacitor 7" />
</div>

---

## ✨ WordQuest có gì?

WordQuest biến việc học từ vựng thành những thử thách ngắn, dễ bắt đầu và có thể quay lại mỗi ngày:

- **Đoán từ kiểu Wordle:** chọn từ dài từ 3 đến 8 chữ cái, nhập phỏng đoán và dùng màu sắc để suy luận vị trí chữ.
- **Gợi ý khi cần:** mở chữ cái, xem nghĩa hoặc từ loại, và loại các phím không cần thiết bằng xu trong game.
- **Học từ sau mỗi ván:** xem phiên âm IPA, từ loại, nghĩa tiếng Việt, định nghĩa và câu ví dụ; nghe phát âm rồi lưu từ vào sổ.
- **Sổ từ vựng cá nhân:** tìm kiếm, lọc theo độ dài, đánh dấu từ đã thuộc, nghe lại và luyện bằng thẻ flashcard.
- **Luyện dịch theo cấp độ:** dịch từ và câu/đoạn văn theo cả hai chiều Anh → Việt, Việt → Anh.
- **WordBot Gia Sư:** đoán từ qua hội thoại, hỏi thêm gợi ý và khám phá cách dùng từ. Có thể kết nối Gemini để nhận phản hồi AI.
- **Ôn tập hằng ngày:** bài kiểm tra 5 câu về nghĩa, nghe phát âm và chính tả; hoàn thành để nhận thưởng và duy trì chuỗi ngày.
- **Tùy chỉnh trải nghiệm:** giao diện sáng/tối/theo thiết bị, ảnh nền riêng, âm thanh và lời nhắc ôn tập.

## 📱 Giao diện theo chức năng

### 🏠 Bắt đầu & cá nhân hóa

| Màn hình chào mừng | Cài đặt giao diện |
| --- | --- |
| <img src="docs/screenshots/welcome.png" alt="Màn hình chào mừng WordQuest" width="240" /> | <img src="docs/screenshots/settings.png" alt="Cài đặt giao diện, ngôn ngữ, ảnh nền và âm thanh" width="240" /> |

### 🎯 Đoán từ & khám phá từ mới

| Thử thách đoán từ | Kết quả và giải nghĩa |
| --- | --- |
| <img src="docs/screenshots/word-guess.png" alt="Màn hình đoán từ với bàn phím và gợi ý" width="240" /> | <img src="docs/screenshots/round-result.png" alt="Kết quả vòng chơi cùng nghĩa, phiên âm và ví dụ" width="240" /> |

### 📚 Sổ từ vựng & ôn tập hằng ngày

| Sổ từ vựng | Bài ôn tập mỗi ngày |
| --- | --- |
| <img src="docs/screenshots/vocabulary-notebook.png" alt="Sổ từ vựng với tìm kiếm và flashcard" width="240" /> | <img src="docs/screenshots/daily-review.png" alt="Bài kiểm tra ôn tập và thử thách từ bí ẩn" width="240" /> |

### 🤖 WordBot Gia Sư

Đoán từ qua hội thoại, đặt câu hỏi để nhận gợi ý và học cách dùng từ trong ngữ cảnh.

<img src="docs/screenshots/wordbot-chat.png" alt="Trò chuyện với WordBot Gia Sư" width="300" />

## 🚀 Bắt đầu

### Yêu cầu

- Node.js **20.19+** hoặc **22.12+**
- npm
- (Tùy chọn) Android Studio, Android SDK và JDK **21+** để build ứng dụng Android

### Chạy trên máy tính

```bash
npm install
npm run dev
```

Mở địa chỉ được in trong terminal, mặc định là `http://localhost:3000`. Lệnh này chạy Express cùng Vite ở chế độ phát triển.

### Kết nối Gemini (tùy chọn)

WordQuest vẫn có thể chơi khi chưa cấu hình Gemini; các tính năng có phản hồi AI sẽ dùng cơ chế dự phòng. Để bật Gemini ở server phát triển:

1. Tạo file `.env` từ mẫu:

   ```powershell
   Copy-Item .env.example .env
   ```

2. Thêm API key vào `.env`:

   ```env
   GEMINI_API_KEY=your_api_key_here
   ```

3. Khởi động lại server bằng `npm run dev`.

**Giữ API key ở phía server.** Không đưa key vào mã frontend hoặc commit file `.env`.

## 🛠️ Lệnh thường dùng

| Lệnh | Tác dụng |
| --- | --- |
| `npm run dev` | Chạy Express + Vite ở chế độ phát triển |
| `npm start` | Chạy server ứng dụng |
| `npm run lint` | Kiểm tra kiểu TypeScript (`tsc --noEmit`) |
| `npm run build` | Build frontend vào thư mục `dist/` |
| `npm run preview` | Xem thử bản frontend đã build |
| `npm run android:sync` | Build web app và đồng bộ tài nguyên vào Android |
| `npm run android:debug` | Tạo APK Android bản debug |
| `npm run android:open` | Mở dự án Android trong Android Studio |

> `npm run preview` chỉ phục vụ bản frontend từ Vite; để dùng các API Gemini trong quá trình phát triển, hãy chạy `npm run dev`.

## 📲 Cài lên điện thoại Android

1. Cài Android Studio và Android SDK; đảm bảo `JAVA_HOME` trỏ tới JDK 21 trở lên.
2. Bật **Tùy chọn nhà phát triển → Gỡ lỗi USB** trên điện thoại rồi kết nối với máy tính.
3. Xác nhận ADB đã nhận thiết bị:

   ```bash
   adb devices
   ```

4. Build APK:

   ```bash
   npm run android:debug
   ```

5. Cài và mở ứng dụng:

   ```bash
   adb install -r android/app/build/outputs/apk/debug/app-debug.apk
   adb shell am start -n com.wordquest.app/.MainActivity
   ```

APK trên là **bản debug** để thử nghiệm, không phải bản phát hành lên cửa hàng ứng dụng.

## 🧱 Công nghệ

- **React 19**, **TypeScript** và **Vite**
- **Tailwind CSS 4**, **Lucide React** và **Motion**
- **Express** cho API từ điển và các tính năng AI
- **Google Gemini** thông qua `@google/genai` (không bắt buộc)
- **Capacitor 7** để đóng gói ứng dụng Android

## 🗂️ Cấu trúc dự án

```text
src/
├── components/     # Màn hình game, WordBot, dịch thuật, sổ từ và ôn tập
├── data/           # Từ vựng, từ điển và nội dung các cấp độ
├── types/          # Kiểu dữ liệu dùng chung
└── utils/          # Luật chơi, lưu tiến độ và âm thanh
server.ts           # Express API và máy chủ phát triển
public/             # Icon và tài nguyên tĩnh
android/            # Dự án Android của Capacitor
docs/screenshots/   # Ảnh giao diện trong README
```

## 💾 Lưu tiến độ

Tiến độ, xu, chuỗi ngày, cài đặt và sổ từ được lưu cục bộ trên thiết bị/trình duyệt hiện tại. Hiện chưa có tài khoản hoặc đồng bộ đám mây; dữ liệu không tự chuyển giữa các thiết bị và có thể mất nếu xóa dữ liệu ứng dụng hoặc dữ liệu trình duyệt.
