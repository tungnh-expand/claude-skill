# pre-pr-review Skill — Hướng dẫn sử dụng

Skill tự động hóa quy trình review chất lượng trước khi tạo PR, dành cho dự án Flutter / Dart.

Vị trí cài đặt (project-level):

```text
.claude/skills/
├── commit-check/
│   └── SKILL.md
├── convention-check/
│   └── SKILL.md
└── pre-pr-review/
    ├── SKILL.md
    └── design-review-checklist.md
```

## Đây là gì

Là bộ skill thực hiện review code Flutter / Dart theo quy trình cố định mỗi lần chạy, gồm kiểm tra commit message, convention code, test và build — rồi xuất báo cáo song ngữ Nhật / Việt và lưu file.

| File | Vai trò |
|---|---|
| `pre-pr-review/SKILL.md` | Quy trình chính: orchestrate toàn bộ các bước, format báo cáo |
| `convention-check/SKILL.md` | 8 rule kiểm tra convention Dart code |
| `commit-check/SKILL.md` | Quy tắc kiểm tra commit message (Conventional Commits + TTP_VN) |
| `pre-pr-review/design-review-checklist.md` | Checklist bổ sung khi có tài liệu thiết kế |


## Các lệnh

| Lệnh | Mục đích |
|---|---|
| `/pre-pr-review` | Gate đầy đủ: commit + branch + convention + test + flutter verify + lưu báo cáo |
| `/convention-check` | Chỉ kiểm tra Dart code convention (8 rules) |
| `/commit-check` | Chỉ kiểm tra commit messages |

## Cách sử dụng

### 1. Yêu cầu đơn giản nhất

```text
/pre-pr-review
```

Claude tự động phát hiện base branch từ remote (`main`, `master`, `develop`):
- Tìm thấy đúng 1 candidate → xác nhận với user rồi chạy
- Tìm thấy nhiều → hỏi user chọn một
- Không tìm thấy → hỏi user nhập tên branch

Không cần paste code hay diff thủ công.

> **Base branch là gì?**
> Là branch mà bạn đã tạo branch hiện tại từ đó.
> Ví dụ: bạn chạy `git checkout -b feature/TTP_VN-1417` từ `develop-202606`
> → base branch là `develop-202606`.

### 2. Chỉ định branch gốc ngay từ đầu

```text
/pre-pr-review develop-202606
```

Hoặc dạng câu tự nhiên:

```text
review trước PR, branch gốc là develop-202606
PR前レビューして、派生元は develop-202606
```

Khi branch được chỉ định ngay trong lệnh, Claude dùng luôn — không hỏi lại.

### 3. Review từ PR number (khi PR đã tạo)

```text
/pre-pr-review PR #123
```

Claude sẽ tìm merge commit từ PR number và lấy diff tự động.

### 4. Review kèm tài liệu thiết kế

```text
/pre-pr-review
<đính kèm tài liệu thiết kế>
```

Ngoài 8 rule convention thông thường, Claude sẽ đối chiếu thêm implementation với spec theo `design-review-checklist.md`.

Tài liệu thiết kế có thể bàn giao theo các hình thức sau:

| Hình thức | Cách bàn giao |
|---|---|
| Dán vào chat | Dán nguyên văn nội dung spec |
| File local (Markdown / PDF / text) | Bàn giao đường dẫn file |
| File local (Excel `.xlsx`) | Bàn giao đường dẫn + tên sheet liên quan |
| File local (PowerPoint `.pptx`) | Bàn giao đường dẫn + số trang liên quan |
| URL (Notion / Confluence) | Bàn giao URL — Claude fetch tự động |
| Figma | Bàn giao screenshot màn hình liên quan (URL Figma không đọc được do auth) |
| Ticket (Jira / GitHub Issue) | Bàn giao URL hoặc số issue |

Nếu tài liệu trải rộng nhiều nguồn hoặc mô tả không rõ, Claude sẽ ghi rõ trong báo cáo phần nào được coi là spec chính.

## Quy trình hoạt động

1. **Validate branch name** — kiểm tra prefix (`feat/` → phải là `feature/`)
2. **Xác định base branch** — auto-detect từ remote (`main`/`master`/`develop`); hỏi user khi không rõ hoặc có nhiều candidate
3. **Lấy diff và đọc file đầy đủ** — không chỉ đọc hunk thay đổi, đọc toàn bộ file để nắm context
4. **Kiểm tra commit messages** — Conventional Commits + ticket `TTP_VN-xxx`
5. **Kiểm tra convention code** (8 rules) — chỉ flag `+` lines là `要修正`; code cũ (non-`+`) tối đa là `検討`
6. **Kiểm tra tài liệu thiết kế** — nếu có, đối chiếu implementation vs. spec
7. **Chạy targeted test** — chỉ chạy `*_test.dart` tương ứng với file thay đổi, đọc nội dung test file
8. **Flutter verify** — `flutter analyze` + `flutter build ios --simulator`
9. **Xuất báo cáo song ngữ** và lưu vào `.claude/output/PR_<branch>_<date>.md`

## Định dạng output

Báo cáo gồm 2 phiên bản liên tiếp (Nhật → Việt), mỗi phiên bản có cấu trúc:

**1. Header** — branch, số commit, số file, bảng tổng hợp số lỗi

**2. Tóm tắt thay đổi** — 2–3 dòng mô tả những gì PR này thay đổi

**3. Chỉ mục lỗi** — phân theo mức độ, tham chiếu file theo dạng `[path:line](path#L)` có thể click:
- `要修正 / Cần sửa` — vi phạm rõ ràng trong code mới, phải sửa trước khi merge
- `検討 / Xem xét` — borderline hoặc vấn đề trong code cũ, không block merge

**4. Kiểm tra** — kết quả targeted test + flutter analyze + flutter build

**5. Kết luận** — có thể merge chưa + danh sách cần test thủ công (nếu có)

File được lưu tại:
```text
.claude/output/PR_<branch-name>_pre-pr-review_<yyyyMMdd>.md
```

## Các rule convention (8 rules)

| Rule | Nội dung |
|---|---|
| 1. Naming | camelCase / PascalCase / snake_case; verb-variable; acronym casing |
| 2. Dead code | Code comment-out, unused import, debug `print`, TODO không có owner |
| 3. Meaningful names | Không dùng tên generic (`data`, `tmp`, `val`), tên widget mơ hồ |
| 4. No abbreviations | Cấm viết tắt trừ danh sách cho phép (ID, URL, API, v.v.) |
| 5. Public API docs | `///` bắt buộc cho shared zone; detect doc cũ khi logic thay đổi |
| 6. EOF newline | Flag khi diff có `\ No newline at end of file` |
| 7. Spec/logic consistency | switch coverage, null/empty handling, edge case |
| 8. UI state coverage | Kiểm tra widget handle đủ loading / success / empty / error |

### Quan điểm bổ sung khi có tài liệu thiết kế

Khi spec được cung cấp, Claude kiểm tra thêm:

| Điểm | Mô tả |
|---|---|
| Spec fulfillment | Tất cả yêu cầu trong spec đã implement chưa |
| Spec deviation | Implementation có khác gì so với spec không |
| Out-of-scope | Có implement gì ngoài spec không |
| UI / screen spec | Layout, văn bản, trạng thái (loading/error/empty) có đúng spec không |
| Validation / Error | Điều kiện validate, message lỗi có khớp spec không |
| Boundary values | Các case biên, case bất thường có được handle không |
| Terminology | Tên màn hình, field, enum có khớp với thuật ngữ trong spec không |

Thiếu sót spec và deviation so với spec → mặc định là `要修正 / Cần sửa`.

## Những điều không làm mặc định

Những mục sau sẽ không thực hiện trừ khi user yêu cầu tường minh:

- Grep toàn bộ project bên ngoài các file thay đổi
- Kiểm tra phía native: `ios/` (`Info.plist`, `Podfile`, v.v.)
- Kiểm tra phía native: `android/` (`AndroidManifest.xml`, `build.gradle`, v.v.)
- Chạy `flutter test` toàn bộ suite (chỉ chạy targeted test)
- Sửa code, commit, đăng comment PR

Khi cần, chỉ rõ trong yêu cầu:

```text
iOS側も確認して
android側も確認して
プロジェクト全体も調べて
全体テストも実行して
```

## Gate rule — điều kiện tạo PR

PR **không được tạo** nếu bất kỳ điều kiện nào sau đây còn tồn tại:

- Còn bất kỳ mục `要修正` nào chưa được tick
- `flutter analyze` fail
- `flutter build ios --simulator` fail

## Các file liên quan

```text
.claude/skills/pre-pr-review/SKILL.md
.claude/skills/pre-pr-review/design-review-checklist.md
.claude/skills/convention-check/SKILL.md
.claude/skills/commit-check/SKILL.md
.claude/output/                          ← báo cáo được lưu ở đây
```
