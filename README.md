# Scamalytics Simple Vercel

Bản dễ nhất: không dùng Next.js, không cần `npm install`, không có build step.

## Deploy Vercel

1. Tạo GitHub repo mới.
2. Upload toàn bộ file trong folder này lên repo. Root repo phải thấy ngay: `index.html`, `style.css`, `script.js`, `api/check.js`, `package.json`.
3. Import repo vào Vercel.
4. Vercel Settings → Environment Variables, thêm:

```env
SCAMALYTICS_USER=your_username_here
SCAMALYTICS_KEY=your_api_key_here
SCAMALYTICS_HOST=https://api11.scamalytics.com/v3
```

Nếu account Scamalytics là EU node, dùng:

```env
SCAMALYTICS_HOST=https://api12.scamalytics.com/v3
```

5. Deploy.

## Vercel Build Settings

- Framework Preset: Other
- Build Command: để trống
- Output Directory: để trống
- Install Command: để trống cũng được
- Root Directory: folder chứa trực tiếp `index.html` và `api`
