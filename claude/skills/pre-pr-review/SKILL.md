---
name: pre-pr-review
description: Unified pre-PR quality gate. Orchestrates commit-check + convention-check + Flutter verification and saves a Markdown report. Trigger on "pre-pr-review", "/pre-pr-review", "review trước PR", "chạy pre-pr-review", "PR前チェック", "PR前レビュー".
---

# Pre-PR Review (Flutter / mobile ttp)

**MANDATORY: Before doing anything, read these three files in full:**
1. `.claude/skills/commit-check/SKILL.md` — commit message rules
2. `.claude/skills/convention-check/SKILL.md` — Dart code convention rules (Rules 1–6)
3. This file — orchestration workflow and report template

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

If the user did not specify a target branch, ask:
> "このブランチの派生元ブランチは何ですか？（例: develop）"

Then get the commit list:
```bash
git log $(git merge-base HEAD <target-branch>)..HEAD --oneline
```

Show the commit list to the user before proceeding.

**If a PR number is given instead:**
```bash
git log --merges --all | grep "<PR-number>"
git diff <merge-commit>^1 <merge-commit>
```

---

## Step 2 — Get the full diff

```bash
git diff $(git merge-base HEAD <target-branch>)
```

Only flag lines starting with `+` (additions/modifications). Context lines and `-` removals are out of scope.

Get the file list too:
```bash
git diff $(git merge-base HEAD <target-branch>) --name-only
```

---

## Step 3 — Run convention checks

Apply the **commit-check rules** from `.claude/skills/commit-check/SKILL.md` to all commits.

Apply the **convention-check rules** (Rules 1–6) from `.claude/skills/convention-check/SKILL.md` to all changed files. Skip generated files as defined in that skill.

Check all rules simultaneously against the diff. For each violation record:
- File path and line number
- The offending snippet (one line)
- A concrete fix suggestion (not "rename this" — say exactly what to change)

**Only flag lines the diff adds or modifies.** If a nearby unchanged line is egregious and the author could reasonably fix it in the same PR, mention it in 検討.

---

## Step 3b — Unit Test Conventions (test files only)

Apply only when the diff includes `*_test.dart` files. Skip entirely if no test files were changed.

Apply only to `+` lines (added/modified). Do not flag unchanged test code.

---

### Rule T0 — Test file placement (要修正)

New `*_test.dart` files must be placed under `test/` mirroring the exact directory structure of `lib/`. A test file created anywhere else (e.g., inside `lib/`) must be flagged.

| Source file | Required test path |
|---|---|
| `lib/utils/app_util.dart` | `test/utils/app_util_test.dart` |
| `lib/screens/login/login_controller.dart` | `test/screens/login/login_controller_test.dart` |

---

### Rule T1 — AAA structure and blank lines (検討)

Every `test()` must follow the **Arrange → Act → Assert** pattern. Each section must be separated by a blank line. The Act→Assert blank line is required even when Arrange is absent.

```dart
// Good: full 3-section pattern
test('masks all but the last 3 digits when input has 10 digits', () {
  const input = '1234567890';

  final actual = maskString(input);

  const expected = '*******890';
  expect(actual, expected);
});

// Good: no Arrange — blank line between Act and Assert still required
test('returns true when email format is valid', () {
  final actual = EmailValidator.isValid('user@example.com');

  expect(actual, isTrue);
});

// Bad: missing blank line between Act and Assert
test('...', () {
  final actual = maskString('1234567890');
  const expected = '*******890';
  expect(actual, expected);
});
```

---

### Rule T2 — Test naming: condition + outcome (検討)

Every `test()` description must include both a **condition** ("when …") and an **outcome**. Neither part may be omitted. Typical order is verb-first: `<outcome> when <condition>`.

**Exception tests** — outcome must start with `throws`:
```dart
test('throws ArgumentError when input is null', () { ... });
```

**Parent group carries the condition** — child `test()` only states the outcome:
```dart
// Good: condition in group, outcome only in test
group('UserService', () {
  group('when user is inactive', () {
    test('throws InactiveUserException', () { ... });
    test('does not update the balance', () { ... });
  });
});
```

```dart
// Bad: missing condition
test('throws E014', () { ... });

// Bad: condition repeated inside test name
group('UserService', () {
  group('when user is inactive', () {
    test('when user is inactive, throws InactiveUserException', () { ... });
  });
});

// Good
test('throws E014 when amounts list is empty', () { ... });
```

---

### Rule T3 — Outermost group name (検討)

The **outermost `group()`** must use the exact exported name of the class or function under test. Descriptive labels are not allowed at this level.

Nested groups (second level and below) may use scenario descriptions (`'edge cases'`, `'when user is inactive'`, etc.).

```dart
// Bad: descriptive label at outermost level
group('masking utility tests', () { ... });

// Good
group('maskString', () { ... });
group('UserRepository', () { ... });
```

---

### Rule T4 — Nested group threshold (検討)

A nested `group()` that contains only one `test()` must be removed — move the `test()` up one level.

```dart
// Bad: nested group with only 1 test
group('maskString', () {
  group('edge cases', () {
    test('returns empty string when input is empty', () { ... });
  });
});

// Good: test moved up
group('maskString', () {
  test('returns empty string when input is empty', () { ... });
});
```

---

### Rule T5 — One assertion per test (要修正)

Each `test()` must contain at most one assertion — either one `expect()` call or one `verify()` call. Do not mix them in the same test. Split into separate tests if more than one check is needed.

```dart
// Bad: two assertions in one test
test('verifies success case', () async {
  final result = await processPayment(params);
  expect(result.length, 1);
  expect(result.status, PaymentStatus.success);
});

// Good: split into two tests — each verifies one thing
test('returns 1 record when processing succeeds', () async {
  final actual = (await processPayment(params)).length;

  const expected = 1;
  expect(actual, expected);
});

test('returns SUCCESS status when processing succeeds', () async {
  final actual = (await processPayment(params)).status;

  const expected = PaymentStatus.success;
  expect(actual, expected);
});
```

---

### Rule T6 — actual / expected variable names (検討)

- The result of Act must be stored in a variable named `actual`. Do not use `result`, `output`, `ret`, etc.
- The expected value must be stored in `expected`. Do not pass literals directly to `expect()`.
- Do not access properties inside `expect()` — extract the value in Act.
- Exception: dedicated matchers (`isNull`, `isTrue`, `isEmpty`, etc.) do not need an `expected` variable.

```dart
// Bad: property access inside expect — extract in Act instead
final actual = await fetchUser('123');
expect(actual.name, 'John');

// Bad: literal passed directly to expect — use expected variable
final actual = maskString('1234567890');
expect(actual, '*******890');

// Good
final actual = (await fetchUser('123')).name;

const expected = 'John';
expect(actual, expected);
```

---

### Rule T7 — Mock tearDown and verify placement (検討)

**tearDown:** When mock objects are **shared** across tests (declared at group level and **not** recreated in every `setUp()`), a `tearDown()` calling `reset()` must exist to clear stubs and call history between tests.

No `tearDown()` is needed if `setUp()` assigns a brand-new mock instance each time — the fresh object already has a clean slate.

**verify placement:** `verify()` calls must be inside the `test()` that cares about them — never inside `tearDown()`.

```dart
// Bad: shared instance, no tearDown — stubs from one test leak into the next
final mockRepository = MockUserRepository();

setUp(() {
  when(() => mockRepository.fetchUser(any())).thenAnswer((_) async => testUser);
});
// no tearDown → stub state accumulates across tests

// Good: add tearDown when mock is shared
final mockRepository = MockUserRepository();

setUp(() {
  when(() => mockRepository.fetchUser(any())).thenAnswer((_) async => testUser);
});

tearDown(() {
  reset(mockRepository);
});

// Preferred: recreate in setUp — no tearDown needed
late MockUserRepository mockRepository;

setUp(() {
  mockRepository = MockUserRepository();
  when(() => mockRepository.fetchUser(any())).thenAnswer((_) async => testUser);
});
```

---

## Step 4 — Flutter verification

Run each command and record the result:

```bash
flutter analyze

flutter test

flutter build ios --simulator --no-codesign
```

If `flutter test` has prerequisites or takes too long, note it and skip — document in the report.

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

- **要修正 / Cần sửa** — clear, unambiguous violations: wrong casing, prohibited abbreviation, dead code, WHAT comment, malformed commit message, missing required documentation
- **検討 / Xem xét** — judgment calls: borderline abbreviations (`auth`, `config`), names that may be valid given domain knowledge, optional documentation candidates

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

## 要修正

- [ ] **`<file>:<line>`** — [<カテゴリ>]
  - <説明と修正方法>
- [ ] **`commit <hash>`** — [コミット]
  - <説明と修正提案>

## 検討

- [ ] **`<file>:<line>`** — [<カテゴリ>]
  - <説明>

## 問題なし

- <ルール名>: OK

## 検証

- [ ] flutter analyze → OK / NG / 未実行
- [ ] flutter test → OK / NG / 未実行 (<理由>)
- [ ] flutter build ios --simulator → OK / NG / 未実行
```

カテゴリ: `命名` `コメント` `略語` `識別子` `コミット` `テスト規約` `ドキュメント` `ブランチ名` `改行`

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

## Cần sửa

- [ ] **`<file>:<line>`** — [<category>]
  - <Mô tả và cách sửa>
- [ ] **`commit <hash>`** — [Commit]
  - <Mô tả và đề xuất sửa>

## Xem xét

- [ ] **`<file>:<line>`** — [<category>]
  - <Mô tả>

## Không có vấn đề

- <rule name>: OK

## Kiểm tra

- [ ] flutter analyze → OK / NG / Chưa chạy
- [ ] flutter test → OK / NG / Chưa chạy (<lý do>)
- [ ] flutter build ios --simulator → OK / NG / Chưa chạy
```

Category labels: `Đặt tên` `Comment` `Viết tắt` `Định danh` `Commit` `Quy ước test` `Tài liệu` `Tên nhánh` `Cuối file`

---

## What to avoid

- **Don't nitpick unchanged code.** Only review what the diff adds or modifies.
- **Don't add unlisted rules.** No line-length, import-order, or style preferences beyond the defined rules.
- **Don't be dogmatic on judgment calls.** Use 検討 for borderline cases.
- **Don't restate the rule list.** Focus on findings — a short category label is enough.
- **Don't mention AI, Claude, or automation** anywhere in the report output.

---

## Gate rule

Do not create a PR if any of the following are true:
- Any `要修正` item is unchecked
- `flutter analyze` fails
- `flutter build ios --simulator` fails