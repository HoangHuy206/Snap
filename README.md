# VidQR Studio — Dynamic Media QR & Social Media Toolkit

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/Live-vidqr--studio.vercel.app-000000?logo=vercel)](https://vidqr-studio.vercel.app/)
[![Release](https://img.shields.io/github/v/release/HoangHuy206/Snap)](https://github.com/HoangHuy206/Snap/releases)

![VidQR Studio Banner](frontend/public/brand/vidqr-studio-banner.png)

> Live Web App: **https://vidqr-studio.vercel.app/** | [Tiếng Việt](#tiếng-việt)

**VidQR Studio** is a free, open-source, self-hostable full-stack platform that brings two practical media workflows into one clean workspace:

1. **Media / File → Dynamic QR Studio:** Upload videos (MP4, MOV, WebM), HD images, PDFs, documents, audio, or ZIP archives (up to 200 MB) to generate a dedicated viewer page and export richly customized QR codes (rounded dots, gradients, embedded logos, themed frames, HD PNG & Vector SVG). Supports **Dynamic QR** so you can replace the underlying file without reprinting the QR code.
2. **Multi-Platform Social Media Toolkit & Instant QR Sharing:** Paste links from TikTok, Douyin, YouTube (Videos & Shorts), Instagram Reels, Facebook, or X/Twitter to inspect available formats, download clean media, extract MP3 audio, grab photo galleries, or turn media directly into a shareable QR code.

---

## Project Structure

- `frontend/` — Next.js (App Router, React, TypeScript, Tailwind CSS) + `qr-code-styling`
- `backend/` — FastAPI + SQLAlchemy (PostgreSQL / SQLite) + Boto3 (Cloudflare R2 / S3 / Local Disk) + `yt-dlp` + `ffmpeg`
- `mobile/` — Capacitor mobile wrapper for Android & iOS (automated APK / unsigned IPA builds via GitHub Actions in [Releases](https://github.com/HoangHuy206/Snap/releases))
- `docker-compose.yml`, `render.yaml`, & `DEPLOY.md` — Self-hosting & cloud deployment guides

---

## Quick Start (Local Development)

### 1. Run Backend (FastAPI)
```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```
With no environment variables configured, the backend automatically runs in zero-config local mode using **SQLite** (`backend/data/snapqr.db`) and local disk storage (`backend/data/uploads/`).

### 2. Run Frontend (Next.js)
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:3000` in your browser.

### 3. Self-Hosting with Docker Compose
```bash
docker compose up -d --build
```
See [DEPLOY.md](DEPLOY.md) for production deployment instructions (Vercel + Railway/Render + Cloudflare R2 + PostgreSQL, or single-VPS Docker Compose).

---

## Contributing & License

Contributions, bug reports, and feature ideas are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
Released under the [MIT License](LICENSE).

---

## Tiếng Việt

Truy cập trực tuyến miễn phí tại: **https://vidqr-studio.vercel.app/**

**VidQR Studio** là nền tảng web mã nguồn mở miễn phí tích hợp 2 công cụ chuyên dụng:

1. **Media / File → Dynamic QR Studio:** Upload video (MP4, MOV, WebM...) hoặc bất kỳ tệp tin nào (ảnh HD, PDF, tài liệu, ZIP, audio lên tới 200 MB) để tạo trang xem riêng biệt và xuất mã QR tùy biến đẹp mắt (chấm tròn, gradient, chèn logo, khung viền chủ đề kèm nhãn tiếng Việt, xuất PNG HD & Vector SVG, hỗ trợ **Dynamic QR** thay đổi file bên trong mà vẫn giữ nguyên mã QR đã in).
2. **Tải Video & Ảnh MXH không dính logo:** Dán liên kết TikTok, Douyin, YouTube (Video & Shorts), Instagram Reels, Facebook, X/Twitter với nút Dán 1 chạm để phân tích chất lượng, tải video không dính watermark nền tảng, tách âm thanh MP3, tải ảnh bộ sưu tập, hoặc chuyển thẳng thành mã QR chia sẻ tức thì.

### Cấu trúc dự án

- `frontend/` — Next.js (App Router, TypeScript, Tailwind CSS) + `qr-code-styling`
- `backend/` — FastAPI + SQLAlchemy (PostgreSQL / SQLite) + Boto3 (Cloudflare R2 / S3 / Local Disk) + `yt-dlp` + `ffmpeg`
- `mobile/` — Capacitor build ứng dụng Android (APK) và iOS (IPA) tự động qua GitHub Actions
- `docker-compose.yml` & `DEPLOY.md` — Hướng dẫn triển khai lên Internet

### Chạy thử trên máy (Local Development)

1. **Chạy Backend (FastAPI):**
   ```bash
   cd backend
   pip install -r requirements.txt
   uvicorn app.main:app --reload --port 8000
   ```
   Mặc định khi chạy local không cấu hình biến môi trường, backend tự dùng **SQLite** (`backend/data/snapqr.db`) và lưu file trên ổ cứng (`backend/data/uploads/`).
2. **Chạy Frontend (Next.js):**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
   Mở trình duyệt tại `http://localhost:3000`.
