# Contributing to VidQR Studio

Thank you for your interest in contributing to **VidQR Studio** (`HoangHuy206/Snap`)!

## How to Contribute

1. **Fork the repository** and create a feature or bugfix branch from `main`:
   ```bash
   git checkout -b feat/your-feature-name
   ```
2. **Run locally** by following the Quick Start instructions in [README.md](README.md):
   - Backend (`backend/`): FastAPI + SQLite/PostgreSQL + local/S3 storage
   - Frontend (`frontend/`): Next.js (App Router, TypeScript, Tailwind CSS)
   - Mobile (`mobile/`): Capacitor wrapper for Android & iOS
3. **Verify your changes** before opening a pull request:
   - Run `npm run lint` and `npm run build` inside `frontend/`.
   - Test backend endpoints against `/api/health` and affected routes.
4. **Open a Pull Request** with a clear description of the problem solved, screenshots for UI updates, and any relevant configuration changes.

## Reporting Issues

When reporting a bug or requesting a feature, please include:
- Steps to reproduce (or sample URL/file type if applicable)
- Expected vs. actual behavior
- Environment details (OS, browser/mobile app version, local vs. Docker deployment)

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
