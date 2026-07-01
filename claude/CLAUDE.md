## Unit Test Conventions

### File placement
Test file must be placed under `test/` **mirroring the same subdirectory structure** as the source file.

| Source | Test |
|---|---|
| `lib/utils/app_util.dart` | `test/utils/app_util_test.dart` |
| `lib/screens/login/repository/login_controller.dart` | `test/screens/login/repository/login_controller_test.dart` |

### Structure — AAA (Arrange-Act-Assert)
Every `test()` block must follow the AAA pattern: **Arrange → Act → Assert**.

Blank lines between sections are **required** — even when Arrange is omitted.

```dart
// Good: all three sections separated by blank lines
test('masks all but the last 3 digits when input is 10 digits', () {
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

// Bad: missing blank lines
test('...', () {
  final actual = EmailValidator.isValid('user@example.com');
  expect(actual, isTrue);
});
```

### Naming — express intent
Test names must include both a **condition** and an **outcome** — both parts are always required. The typical English order is verb-first: `<outcome> when <condition>`.

```dart
// Good
test('returns empty string when input is empty', () { ... });
test('throws E014 when amounts list is empty', () { ... });
test('calls checkDuplicate when skipDuplicateCheck is false', () { ... });

// Bad: missing condition
test('throws E014', () { ... });

// Bad: missing outcome
test('when input is empty', () { ... });
```

**Exception tests** — outcome is always `throws <ErrorType>`:
```dart
test('throws ArgumentError when input is null', () { ... });
```

**Parent group carries the condition** — child test only states the outcome:
```dart
// Good: outermost group = exported name; nested group = condition; test = outcome only
group('PaymentService', () {
  group('when the transaction data is inconsistent', () {
    test('sends an alert email to the ops team', () { ... });
    test('does not update the balance', () { ... });
  });
});

// Bad: redundant — condition repeated inside test name
group('PaymentService', () {
  group('when the transaction data is inconsistent', () {
    test('when the transaction data is inconsistent, sends an alert email', () { ... });
  });
});
```

### Organisation — group by method
The **outermost `group()`** must use the exact exported name of the entity under test (function, class, or method). Do not use descriptive labels at the outermost level.

Reason: grepping by function name will immediately locate the matching test; when you rename, editor-wide rename covers both source and test.

**Nested groups** (second level and below) can use scenario descriptions: `'edge cases'`, `'when user is inactive'`, `'error cases'`, etc.

```dart
// Good: outermost = exact exported name; nested = scenario description
group('maskString', () {
  group('edge cases', () { ... });
  group('normal cases', () { ... });
});

group('UserRepository', () {
  group('fetchUser', () {
    group('when user does not exist', () { ... });
  });
});

// Bad: descriptive label at outermost level
group('masking utility tests', () { ... });
group('fetch user logic', () { ... });
```

Create a **nested group only when it contains 2 or more `test()` blocks**. If a nested group would hold only one test, remove it and move the test up one level.

```dart
// Good: nested group has 2 tests
group('maskString', () {
  group('edge cases', () {
    test('returns empty string when input is empty', () { ... });
    test('returns input unchanged when shorter than mask length', () { ... });
  });
});

// Bad: nested group with only 1 test — remove it, move the test up
group('maskString', () {
  group('edge cases', () {
    test('returns empty string when input is empty', () { ... });
  });
});
```

### One assertion per test
Each `test()` verifies exactly **one** thing — one `expect()` call or one `verify()` call. Do not mix them in the same test.

If multiple things need verifying, split them into separate tests.

```dart
// Good: each test verifies one thing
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

// Bad: one test verifies two things
test('verifies success case', () async {
  final result = await processPayment(params);
  expect(result.length, 1);
  expect(result.status, PaymentStatus.success);
});
```

### actual / expected naming
Standardised naming makes every test structurally identical, so reviewers focus on content rather than form.

- The result of **Act** goes into a variable named **`actual`**. Do not use `result`, `output`, `ret`, or similar.
- `actual` must hold the **exact value being verified**. Do not access properties inside `expect()` — extract the value during Act.
- The expected value goes into a variable named **`expected`**. Do not pass literals directly to `expect()`.
- Use `expect(actual, expected)` for primitives and objects alike.
- **Exception:** when using a dedicated semantic matcher (`isNull`, `isTrue`, `isFalse`, `isEmpty`, `isNotEmpty`, `throwsArgumentError`, etc.), skip the `expected` variable — the matcher already expresses the intent.

```dart
// Good: expected as a named variable
test('returns masked string when input is valid', () {
  final actual = maskString('1234567890');

  const expected = '*******890';
  expect(actual, expected);
});

// Good: dedicated matcher — no expected variable needed
test('returns null when user does not exist', () async {
  final actual = await repository.findUser('unknown-id');

  expect(actual, isNull);
});

// Bad: property access inside expect
final actual = await fetchUser('123');
expect(actual.name, 'John'); // wrong — extract the property in Act

// Bad: literal passed directly to expect
expect(maskString('1234567890'), '*******890');
```

### Test Data Builder (Factory Function)
Prepare a factory function with sensible defaults. Each test overrides only the values meaningful to that specific case — the difference becomes the intent.

```dart
// Factory function with default values + named overrides
PaymentParams createPaymentParams({
  List<Amount>? amounts,
  bool? skipDuplicateCheck,
}) {
  return PaymentParams(
    userId: 'user-1',
    merchantId: 'merchant-1',
    shopId: 'shop-1',
    skipDuplicateCheck: skipDuplicateCheck ?? true,
    amounts: amounts ?? [const Amount(value: 500, serviceId: 'service-1')],
    idempotencyKey: 'key-1',
  );
}

// Only the meaningful difference "amounts is empty" is visible
test('throws E014 when amounts list is empty', () {
  final params = createPaymentParams(amounts: []);
  ...
});
```

### Branch coverage
Write one test for each branch of the code — `if/else`, `switch`, ternary, early return, `null` check.

For functions that are pure transformations (no branches), write tests for representative input/output pairs, because the transformation rule itself is the spec.

Do **not** write tests that only verify string content or output format when that content is unrelated to any branch.

```dart
// Good: each branch has a test
test('returns 1 warning when project field is empty', () { ... });   // branch: project == '-'
test('returns 0 warnings when all fields are filled', () { ... });   // branch: else

// Good: pure transformation — test representative I/O pairs
test('converts international format +81 to domestic format 0', () {
  final actual = toLocalPhoneNumber('+819012345678');

  const expected = '09012345678';
  expect(actual, expected);
});

// Bad: verifies warning message content — unrelated to any branch
test('includes member name in warning text when project is empty', () { ... });
```

### Mocking
Replace external dependencies (repositories, APIs, databases, notifications) with mocks to keep tests fast, isolated, and side-effect-free. Prefer `mocktail` (no code generation required); use `mockito` when the project already uses it.

**Standard pattern — recreate in `setUp()`:** assign a new mock instance each time. No `tearDown()` needed because each test starts with a fresh object.

```dart
// mocktail syntax — recreate each test, no tearDown needed
late MockUserRepository mockRepository;

setUp(() {
  mockRepository = MockUserRepository();
  when(() => mockRepository.fetchUser(any())).thenAnswer((_) async => testUser);
});
```

**When mock is shared across tests** (not recreated), add `tearDown()` with `reset()` to clear stubs and call history:

```dart
final mockRepository = MockUserRepository(); // shared instance

setUp(() {
  when(() => mockRepository.fetchUser(any())).thenAnswer((_) async => testUser);
});

tearDown(() {
  reset(mockRepository); // clear stubs and call history
});
```

Verify mock calls inside the test that cares about them — not in `tearDown`:

```dart
test('calls repository once when user ID is valid', () async {
  await userService.loadProfile('user-1');

  verify(() => mockRepository.fetchUser('user-1')).called(1);
});
```

### TDD — Red → Green → Refactor
When implementing a new function or feature, write the test first.

1. **Red** — write a failing test for one expected behaviour. Confirm it fails (a test that never fails proves nothing).
2. **Green** — write the minimal implementation to make it pass. Confirm it turns green.
3. **Refactor** — clean up duplication, names, and structure while keeping tests green. If green breaks, revert.

Repeat for the next branch or case.

---

## PR Workflow

> This workflow is shared across repos. Each repo has its own name:
> - `ttp-yomsubi-admin` → **hontai**
> - `ttp-yomsubi-web` → **web admin**
> - `ttp-flutter` → **mobile ttp**

```
pre-pr-review → fix 要修正 → re-check → create PR → upload report to SharePoint
```

### Skills

| Command | Mục đích |
|---|---|
| `/pre-pr-review` | Full gate: commit check + convention check + flutter verify + save report |
| `/commit-check` | Chỉ kiểm tra commit messages (Conventional Commits) |
| `/convention-check` | Chỉ kiểm tra Dart code conventions (naming, dead code, abbreviations, v.v.) |

### Step 1 — Pre-PR Review (before PR)

Run in Claude Code chat: **`/pre-pr-review`**

Claude sẽ tự động:
1. Hỏi branch gốc (branch mà bạn tạo branch hiện tại từ đó)
2. Chạy `git diff` để lấy toàn bộ thay đổi — không cần paste thủ công
3. Chạy `/commit-check` → kiểm tra tất cả commit messages
4. Chạy `/convention-check` → kiểm tra toàn bộ code thay đổi
5. Chạy `flutter analyze`, `flutter test`, `flutter build ios --simulator`
6. Gộp kết quả vào báo cáo và lưu vào `.claude/output/PR_<branch>_pre-pr-review_<yyyyMMdd>.md`

**Option A — from local branch (no PR number):**

1. Claude asks for the base branch. Example: `feature/TTP_VN-1417` was branched from `develop-202606`.
2. Claude runs `git diff $(git merge-base HEAD <base-branch>)` and analyzes all changed files automatically.

**Option B — from PR number (when PR already exists):**

1. Claude finds the merge commit via `git log --merges --all | grep "<PR-number>"`.
2. Claude runs `git diff <merge-commit>^1 <merge-commit>` and analyzes all changed files.

Priority levels: `要修正` (must fix) · `検討` (consider)

**The report is a quality gate — do not submit the PR if any `要修正` items remain, or if `flutter analyze` / `flutter build` fails.**

**MANDATORY: Before running pre-pr-review, always read the following skill files in full:**
- `.claude/skills/commit-check/SKILL.md` — commit message rules
- `.claude/skills/convention-check/SKILL.md` — Dart code convention rules
- `.claude/skills/pre-pr-review/SKILL.md` — orchestration workflow and report template

**Never generate the report from memory — always re-read the skill files first.**

### Step 2 — Fix 要修正 items, then re-run

After fixing, run `/pre-pr-review` again to confirm no items remain.

### Step 3 — Upload to SharePoint

Upload `.claude/output/PR_<branch>_pre-pr-review_<yyyyMMdd>.md` to SharePoint.
Do not attach it to the PR.