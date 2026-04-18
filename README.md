# Khảo sát CSNS Salon 2026 — 30Shine

Form khảo sát Chính sách Nhân sự cho 2 vị trí Salon:

- **Stylist** — 36 câu, ~12 phút
- **Skinner** — 45 câu, ~15 phút

## Cấu trúc

- `index.html` — form duy nhất (chọn vị trí → hiện đúng bộ câu hỏi)
- Data được gửi về 1 Google Sheet, route vào 2 tab `Skinner` / `Stylist` bằng Apps Script

## Deploy

Tự động deploy qua GitHub Actions → GitHub Pages khi push lên branch `main`.

URL live: `https://<username>.github.io/<repo>/`

## Cập nhật Google Apps Script URL

Sau khi deploy Apps Script và lấy được Web App URL, mở `index.html` và thay dòng:

```javascript
const GOOGLE_SCRIPT_URL = '';
```

thành URL của Apps Script.

## Setup backend

Xem file `apps_script_csns.gs` trong thư mục gốc dự án (`Khảo sát CSNS/`).
