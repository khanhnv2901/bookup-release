# BookUp — bản phát hành / releases

**Tiếng Việt** · [English](#english)

BookUp là ứng dụng máy tính (Windows, macOS, Linux) để **đọc và nghe sách**: nhập EPUB/PDF (kể cả sách scan, qua OCR), đọc với giao diện dễ chịu, nghe sách nói bằng giọng đọc tiếng Việt (VieNeu) và tiếng Anh (Kokoro) chạy ngay trên máy, dịch hai chiều Việt ↔ Anh. Dữ liệu ở lại trên máy bạn.

> Repo này **chỉ chứa bản phát hành và workflow phát hành**. Mã nguồn nằm ở một repo riêng.

## Tải về

Vào trang tải: **<https://khanhnv2901.github.io/bookup-release/>** (tự chọn đúng bản cho máy bạn), hoặc lấy file ở [Releases](https://github.com/khanhnv2901/bookup-release/releases/latest).

| Hệ điều hành | File | Cài |
|---|---|---|
| Windows 10/11 | `BookUp_<ver>_x64-setup.exe` (hoặc `.msi`) | Bấm đúp → Tiếp → Cài, không cần quyền quản trị |
| macOS 12+ | `BookUp_<ver>_universal.dmg` | Kéo vào Applications |
| Linux x86-64 | `.AppImage`, `.deb`, `.rpm` | AppImage: cho phép chạy rồi bấm đúp; deb/rpm: mở bằng trình cài phần mềm |

Bản hiện tại **chưa ký số**: lần mở đầu Windows SmartScreen ("More info → Run anyway") và macOS Gatekeeper (chuột phải → Open) sẽ cảnh báo; hướng dẫn có hình ở trang tải. App tự kiểm tra bản mới (tối đa mỗi ngày một lần) và tự cập nhật từ Release của repo này. Giọng đọc, OCR và dữ liệu ngôn ngữ là *thành phần tải thêm*, tải bằng một nút trong app từ Release `components`.

Báo lỗi: [Issues](https://github.com/khanhnv2901/bookup-release/issues) (trong app có nút "Sao chép chi tiết lỗi").

## Dành cho người bảo trì

Kiến trúc: mã nguồn ở repo **private** `khanhnv2901/bookup`; các workflow ở repo public này (Actions miễn phí) checkout mã nguồn bằng *deploy key chỉ-đọc*, build rồi phát hành ở đây để người dùng tải không cần đăng nhập. Mọi workflow **chỉ** chạy bằng `workflow_dispatch` (không `push`/`pull_request`, fork không chạy được). Sơ đồ và lý do: `docs/DISTRIBUTION.md` §8.0 trong repo nguồn.

### Secret cần có (Settings → Secrets and variables → Actions)

| Secret | Bắt buộc | Dùng cho |
|---|---|---|
| `SOURCE_DEPLOY_KEY` | có | Khóa SSH **riêng** của deploy key chỉ-đọc (public key thêm vào Settings → Deploy keys của repo `bookup`, KHÔNG tick "Allow write access") |
| `TAURI_SIGNING_PRIVATE_KEY` | có | Khóa riêng ed25519 ký gói cập nhật và `components.json` (khóa công khai nằm trong app) |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | nếu khóa có mật khẩu | Mật khẩu của khóa trên |
| `APPLE_CERTIFICATE`, `APPLE_CERTIFICATE_PASSWORD`, `APPLE_SIGNING_IDENTITY`, `APPLE_ID`, `APPLE_PASSWORD`, `APPLE_TEAM_ID` | tùy chọn | Ký + notarize macOS (có đủ thì tự bật) |
| `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`, `AZURE_TENANT_ID`, `AZURE_TRUSTED_SIGNING_ENDPOINT`, `AZURE_TRUSTED_SIGNING_ACCOUNT`, `AZURE_TRUSTED_SIGNING_PROFILE` | tùy chọn | Ký Windows bằng Azure Trusted Signing |

Cấu hình một lần khác: Settings → Pages → Source = **GitHub Actions**; nên đặt Settings → Actions → General → "Fork pull request workflows" ở mức nghiêm nhất.

### Workflow

| Workflow | Việc làm |
|---|---|
| `release.yml` | Build Windows/macOS/Linux từ `source_ref`, tạo **Release nháp** (tag = version) kèm `latest.json` |
| `components.yml` | Dựng gói giọng/OCR/Tesseract/tessdata, ký `components.json`, đưa lên Release tag `components` |
| `pages.yml` | Xuất bản `site/` của repo nguồn lên GitHub Pages |
| `ci.yml` | (tùy chọn) `cargo test` 3 hệ điều hành cho một ref của repo nguồn |

```powershell
gh workflow run release.yml -R khanhnv2901/bookup-release -f source_ref=v0.1.0
gh workflow run components.yml -R khanhnv2901/bookup-release -f source_ref=main
gh workflow run pages.yml -R khanhnv2901/bookup-release -f source_ref=main
```

Quy trình phát hành: tăng version + `CHANGELOG.md` + tag trong repo nguồn → chạy `release.yml` → kiểm tra Release nháp → **Publish**. Quy tắc bảo mật workflow: không in secret, không `set -x` quanh bước dùng khóa, `permissions:` tối thiểu, action ghim SHA đầy đủ (cập nhật SHA thủ công khi nâng phiên bản).

---

## English

BookUp is a desktop app (Windows, macOS, Linux) for **reading and listening to books**: import EPUB/PDF (scanned books too, via OCR), read comfortably, listen with on-device Vietnamese (VieNeu) and English (Kokoro) voices, and translate Vietnamese ↔ English. Your data stays on your machine.

> This repository holds **releases and release workflows only**. The source code lives in a separate private repository.

### Download

Use the download page **<https://khanhnv2901.github.io/bookup-release/>** (picks the right build for your computer) or grab a file from [Releases](https://github.com/khanhnv2901/bookup-release/releases/latest).

| OS | File | Install |
|---|---|---|
| Windows 10/11 | `BookUp_<ver>_x64-setup.exe` (or `.msi`) | Double-click → Next → Install; no admin rights needed |
| macOS 12+ | `BookUp_<ver>_universal.dmg` | Drag to Applications |
| Linux x86-64 | `.AppImage`, `.deb`, `.rpm` | AppImage: make executable and run; deb/rpm: open with your software installer |

The current build is **not code-signed**: Windows SmartScreen ("More info → Run anyway") and macOS Gatekeeper (right-click → Open) warn on first launch; the download page has screenshots. The app checks for updates (at most once a day) and updates itself from this repository's Releases. Voices, OCR and language data are optional components downloaded with one click inside the app from the `components` release.

Report problems in [Issues](https://github.com/khanhnv2901/bookup-release/issues) (the app has a "Copy error details" button).

### For maintainers

The source is in the **private** repo `khanhnv2901/bookup`. The workflows here (free Actions minutes on a public repo) check it out with a **read-only deploy key**, build, and publish here so end users can download without signing in. Every workflow is `workflow_dispatch` only (no `push`/`pull_request`, so forks cannot run them). See the secrets table above (`SOURCE_DEPLOY_KEY`, `TAURI_SIGNING_PRIVATE_KEY`, optional Apple/Azure signing secrets), enable Pages with Source = GitHub Actions, then use the `gh workflow run` commands above. Workflow rules: never print secrets, no `set -x` around key-using steps, minimal `permissions:`, actions pinned to full SHAs.
