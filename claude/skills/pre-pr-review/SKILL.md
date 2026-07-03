---
name: pre-pr-review
description: Unified pre-PR quality gate. Orchestrates commit-check + convention-check + Flutter verification and saves a Markdown report. Trigger on "pre-pr-review", "/pre-pr-review", "review trước PR", "chạy pre-pr-review", "PR前チェック", "PR前レビュー".
---

# Pre-PR Review (Flutter / mobile ttp)

**MANDATORY: Before doing anything, read these files in full:**
1. `.claude/skills/commit-check/SKILL.md` — commit message rules
2. `.claude/skills/convention-check/SKILL.md` — Dart code convention rules (Rules 1–8)
3. This file — orchestration workflow and report template
4. `.claude/skills/pre-pr-review/design-review-checklist.md` — **only if the user provides a design document or spec**

**Never generate the report from memory.**

**IMPORTANT — no AI attribution:** The review report MUST NOT mention AI, Claude, an LLM, or automated generation in any form. Do NOT add lines such as "Generated with Claude", co-authored-by trailers, or any tool credit. The report MUST read as if written by a human reviewer.

---

## Step 1 — Determine the base branch

### 1a — Validate the current branch name

```bash
git rev-parse --abbrev-ref HEAD
```

**Flag as 要修正** if the branch name starts with `feat/` — the correct prefix is `feature/`.

Example: `feat/TTP_VN-1417` → must be renamed to `feature/TTP_VN-1417`.

Other prefixes (`fix/`, `hotfix/`, `bugfix/`, `refactor/`, `chore/`, `docs/`, `test/`, `release/`) are acceptable.

### 1b — Get the base branch

If the user specified a target branch directly (e.g. `/pre-pr-review develop-202606` or "base branch là develop"), use it immediately — do not ask.

If the user did not specify a target branch, **auto-detect** by running:

```bash
git branch -r | grep -E "origin/(main|master|develop)" | sed 's/origin\///'
```

**Decision logic:**
- Exactly one candidate found → use it as the default, confirm with the user before proceeding:
  > "Base branch を `<candidate>` として進めます。別のブランチを使う場合は教えてください。"
- Multiple candidates found → list them and ask the user to choose:
  > "派生元ブランチを選んでください: `main` / `develop` / ..."
- No candidate found → ask the user directly:
  > "派生元ブランチ名を教えてください。（例: develop-202606, main）"

Then get the commit list and show it before proceeding:
```bash
git log $(git merge-base HEAD <target-branch>)..HEAD --oneline
```

**If a PR number is given instead:**
```bash
git log --merges --all | grep "<PR-number>"
git diff <merge-commit>^1 <merge-commit>
```

---

## Step 2 — Get the full diff and read changed files

```bash
# List changed files
git diff $(git merge-base HEAD <target-branch>) --name-only

# Full diff for analysis
git diff $(git merge-base HEAD <target-branch>)
```

**Reading scope:**
- Read the **full content** of every changed file — not just the diff hunks
- Do **not** grep across the whole project
- Do **not** check `ios/` or `android/` directories unless the user explicitly requests it
- Lines starting with `+` → eligible for 要修正 or 検討
- Lines NOT starting with `+` (existing code) → **検討 only**, never 要修正

Only flag lines that are `+` (additions/modifications). Context lines and `-` removals are out of scope for 要修正.

---

## Step 3 — Run convention checks

Apply the **commit-check rules** from `.claude/skills/commit-check/SKILL.md` to all commits.

Apply the **convention-check rules** (Rules 1–8) from `.claude/skills/convention-check/SKILL.md` to all changed files. Read full file content for context. Skip generated files as defined in that skill.

**If the user provided a design document or spec:** also apply `.claude/skills/pre-pr-review/design-review-checklist.md` to check whether the implementation matches the spec.

For each violation record:
- File path and line number as a markdown link: `[path:line](path#Lline)`
- The offending snippet (one line)
- A concrete fix suggestion (not "rename this" — say exactly what to change)

**Only flag lines the diff adds or modifies for 要修正.** If a nearby unchanged line has an issue, it may appear in 検討.

---

## Step 4 — Test and Flutter verification

### 4a — Targeted test run

Before running full checks, identify the test files corresponding to each changed file and run only those:

```bash
# Example: lib/foo/bar.dart changed → run test/foo/bar_test.dart
flutter test test/foo/bar_test.dart test/baz/qux_test.dart
```

Then read the content of each identified `*_test.dart` and verify:
- Existing tests still align with the changed behavior
- New logic added in `+` lines is covered by tests
- No test references a symbol that was renamed or deleted

If no corresponding test file exists, note it in the report.

### 4b — Flutter verification

```bash
flutter analyze

flutter build ios --simulator --no-codesign
```

---

## Step 5 — Produce the report

Output the report in **two sections: Japanese first, then Vietnamese**. See the report format below.

---

## Step 6 — Save the result

Get the current branch name and sanitize it for use as a filename (replace `/` with `-`):

```bash
git rev-parse --abbrev-ref HEAD
# e.g. feature/TTP_VN-1417 → feature-TTP_VN-1417
```

Filename: `PR_<sanitized-branch-name>_pre-pr-review_<yyyyMMdd>.md`

Example: `PR_feature-TTP_VN-1417_pre-pr-review_20260527.md`

Save the full report (both JP and VN sections) to `.claude/output/`:

```bash
mkdir -p .claude/output
```

---

## Priority levels

- **要修正 / Cần sửa** — clear, unambiguous violations in `+` lines: wrong casing, prohibited abbreviation, dead code, malformed commit message, missing required documentation, spec deviation
- **検討 / Xem xét** — judgment calls, borderline cases, or issues found in existing (non-`+`) code: borderline abbreviations (`auth`, `config`), names that may be valid given domain knowledge, optional documentation candidates

When in doubt, prefer 検討 over 要修正. The author knows the codebase.

---

## Report format

### Japanese version

```markdown
# コードレビュー結果

**ブランチ:** `<branch>` → `<target-branch>`  
**対象:** <N> commits, <N> files  
**判定:** 要修正 <N>件 / 検討 <N>件

| 優先度 | 件数 |
| ------ | ---- |
| 要修正 | N    |
| 検討   | N    |

## 変更内容サマリ

<このPRで何が変わったかを2–3行で記述>

## 要修正

- [ ] **[`<file>:<line>`](<file>#L<line>)** — [<カテゴリ>]
  - <説明と修正方法>
- [ ] **`commit <hash>`** — [コミット]
  - <説明と修正提案>

## 検討

- [ ] **[`<file>:<line>`](<file>#L<line>)** — [<カテゴリ>]
  - <説明>

## 問題なし

- <ルール名>: OK

## 検証

- [ ] 対応テスト → OK / NG / 対応テストなし (<テストファイル名>)
- [ ] flutter analyze → OK / NG / 未実行
- [ ] flutter build ios --simulator → OK / NG / 未実行

## 結論

- **マージ可否:** OK / NG
- **手動テスト推奨:** <確認すべき画面・操作（任意）>
```

カテゴリ: `命名` `コメント` `略語` `識別子` `コミット` `テスト` `ドキュメント` `ブランチ名` `改行` `ロジック` `UI状態` `仕様`

---

### Vietnamese version

```markdown
# Kết quả review code

**Nhánh:** `<branch>` → `<target-branch>`  
**Phạm vi:** <N> commits, <N> files  
**Kết luận:** Cần sửa <N> mục / Xem xét <N> mục

| Ưu tiên | Số mục |
| ------- | ------ |
| Cần sửa | N      |
| Xem xét | N      |

## Tóm tắt thay đổi

<Mô tả 2–3 dòng về những gì thay đổi trong PR này>

## Cần sửa

- [ ] **[`<file>:<line>`](<file>#L<line>)** — [<category>]
  - <Mô tả và cách sửa>
- [ ] **`commit <hash>`** — [Commit]
  - <Mô tả và đề xuất sửa>

## Xem xét

- [ ] **[`<file>:<line>`](<file>#L<line>)** — [<category>]
  - <Mô tả>

## Không có vấn đề

- <rule name>: OK

## Kiểm tra

- [ ] Test tương ứng → OK / NG / Không có test (<tên file test>)
- [ ] flutter analyze → OK / NG / Chưa chạy
- [ ] flutter build ios --simulator → OK / NG / Chưa chạy

## Kết luận

- **Có thể merge:** Được / Chưa được
- **Cần test thủ công:** <màn hình / thao tác cần kiểm tra (nếu có)>
```

Category labels: `Đặt tên` `Comment` `Viết tắt` `Định danh` `Commit` `Tài liệu` `Tên nhánh` `Cuối file` `Logic` `UI State` `Thiết kế`

---

## What to avoid

- **Don't flag non-`+` lines as 要修正** — existing code issues are 検討 at most.
- **Don't nitpick unchanged code.** Only review what the diff adds or modifies for 要修正.
- **Don't add unlisted rules.** No line-length, import-order, or style preferences beyond the defined rules.
- **Don't be dogmatic on judgment calls.** Use 検討 for borderline cases.
- **Don't restate the rule list.** Focus on findings — a short category label is enough.
- **Don't mention AI, Claude, or automation** anywhere in the report output.
- **Don't grep the whole project** — only analyze changed files.

---

## Gate rule

Do not create a PR if any of the following are true:
- Any `要修正` item is unchecked
- `flutter analyze` fails
- `flutter build ios --simulator` fails
