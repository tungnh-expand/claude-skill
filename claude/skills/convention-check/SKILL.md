---
name: convention-check
description: Audits Dart/Flutter code changes against the team's coding conventions (naming, dead code, meaningful identifiers, abbreviations, public API docs) and returns a prioritized report. Trigger when the user asks to review, check, audit, or validate code changes — "check this PR", "review my code", "convention check", "lint this change". Auto-fetches the git diff; the user does not need to paste anything.
---

# Convention Check (Flutter/Dart — Code)

Audits code changes against the team's eight Dart coding conventions and produces a prioritized, actionable report.

> For commit message checks, use `/commit-check` instead.

## How to get the diff

**Do not ask the user to paste a diff, and do not ask them to select files.** Retrieve and analyze everything automatically:

### Step 1 — Identify the base branch

- If the user provided a base branch or PR number, use it.
- Otherwise ask: *"What is the base branch? (e.g., main, develop)"*

### Step 2 — Get the full diff and read changed files

```bash
# List changed files (for display only)
git diff $(git merge-base HEAD <base-branch>) --name-only

# Full diff for analysis
git diff $(git merge-base HEAD <base-branch>)
```

Then **read the full content of every changed file** — not just the diff hunks. This provides context to detect issues that are not visible from the diff alone.

Do not grep the whole project. Do not check `ios/` or `android/` directories unless the user explicitly requests it.

Skip generated files automatically (see below) — do not ask the user to choose.

## Files to ignore (auto-generated)

- `*.g.dart`, `*.freezed.dart`, `*.mocks.dart`, `*.gen.dart`, `*.config.dart`
- Anything under `build/`, `.dart_tool/`, `ios/Pods/`, `android/.gradle/`, `.flutter-plugins*`
- `pubspec.lock`

If the diff is dominated by generated files, mention this and focus on the hand-written changes.

---

## Reading scope — flagging rules by line type

| Line type | Eligible for |
|---|---|
| `+` lines (added or modified in this PR) | **要修正** or **検討** |
| Non-`+` lines (existing code, read for context) | **検討** only — never **要修正** |

Only raise issues on existing code when they are directly relevant to understanding or validating the change.

---

## The eight rules

Evaluate all eight rules. Collect **all** violations before writing the report.

---

### Rule 1 — Naming conventions (camelCase / PascalCase / snake_case)

| Entity | Style | Examples |
|---|---|---|
| Variables, functions, parameters, methods | `lowerCamelCase` | `userCount`, `fetchProfile()`, `defaultTimeout` |
| Classes, enums, typedefs, extensions, mixins | `UpperCamelCase` | `UserService`, `OrderStatus`, `Disposable` |
| Files, directories, library names | `snake_case` | `user_service.dart`, `login_screen.dart` |
| Private identifiers | leading `_` | `_internalCache`, `_LoginFormState` |
| DB / persistence table names | `snake_case` | `user_accounts`, `order_items` |
| Import prefixes | `snake_case` | `import 'foo.dart' as my_prefix;` |

Key checks:
- **State classes:** `_MyWidgetState` for `MyWidget extends StatefulWidget` — flag missing leading underscore.
- **Constants:** `lowerCamelCase` (not `SCREAMING_SNAKE_CASE`).
- **Acronyms:** `HttpClient`, `parseJsonResponse`, `userId` — flag `HTTPClient`, `parseJSONResponse`, `userID`.
- **File names:** a file named `LoginScreen.dart` is wrong even if the class inside is correct → `login_screen.dart`.
- **Persistence layer:** SQLite/Drift/Isar/Hive table/collection names must be `snake_case`.
- **Variable/parameter names must be nouns or adjectives — never start with a verb:**
  - `final fetchUser = ...` → `final user`; `final calculateTotal = ...` → `final total`
  - Boolean predicates starting with `is`, `has`, `can`, `should` are fine: `isLoading`, `hasError`, `canSubmit`
  - Methods and functions may (and should) start with verbs: `fetchUser()`, `calculateTotal()`

---

### Rule 2 — Remove dead code

**Flag:**
- Commented-out executable code that serves no purpose
  - `// final oldResult = legacyCompute(x);`
  - Large `/* … widget tree … */` blocks left after a refactor
- Unused `import` statements
- Debug `print()` calls left in production code
- Leftover `// TODO` without an owner name or ticket reference

**Don't flag:**
- `// TODO(name): explanation` — has an owner, valid
- `// reason why this code exists`
- `///` dartdoc comments
- License headers
- `// ignore: <lint_rule>` directives

Heuristic for commented-out code: removing the comment markers produces syntactically valid Dart of the same shape → it is dead code.

---

### Rule 3 — Use meaningful variable and function names

Flag:
- **Single-letter names outside tight scope** — loop `i`, short callback `e`, coordinates `x/y` are fine. `final d = await getUser()` at function scope is not.
- **Generic placeholders:** `data`, `info`, `tmp`, `temp`, `foo`, `bar`, `obj`, `val`, `result` — when a more specific name is obvious from context.
- **Type-in-name:** `userList` → `users`; `userMap` → `usersById`; `stringName` → the actual concept.
- **Generic widget names:** `Widget1`, `MyButton`, `CustomContainer` → `PrimaryButton`, `CartItemTile`.
- **Noise callbacks:** `onTap1`, `handler2` → name by what they do (`onLoginPressed`, `handleRefresh`).

Always propose a specific rename, not just "rename this."

---

### Rule 4 — No abbreviations (except widely-known ones: ID, URL, etc.)

**Allowed — do not flag:**
```
ID, URL, URI, HTTP, HTTPS, API, UI, UX, DB, SQL, HTML, CSS, JS, TS,
JSON, XML, YAML, CSV, PDF, CPU, GPU, RAM, IO, OS, UUID, ISO, UTC, TZ,
TLS, SSL, DNS, IP, TCP, UDP, REST, gRPC, CLI, SDK, CDN, JWT, OAuth,
MD5, SHA, CORS, env, iOS, MVVM, MVC, DI, IoC, ORM, BLoC, SVG,
PNG, JPG, GIF, RGB, RGBA, DP, SP, PX, FPS, APK, AAB, IPA, ADB, FCM,
APNs, ref (Riverpod Ref/WidgetRef only)
```

**Flag everything else:**

| Abbreviation | Fix |
|---|---|
| `usr` | `user` |
| `btn` | `button` |
| `msg` | `message` |
| `ctrl` | `controller` |
| `txt` / `txtCtrl` | `text` / `textController` |
| `nav` | `navigator` |
| `cfg` | `config` |
| `calc` | `calculate` |
| `pkg` | `package` |
| `pwd` / `pw` | `password` |
| `dur` | `duration` |
| `pos` | `position` |
| `idx` | `index` |
| `len` | `length` |
| `arr` | rename to what the list contains |
| `vm` | `viewModel` |
| `repo` | `repository` (unless referring to a Git repo) |

**Borderline → use 検討 (Consider):**
- `ctx` — very common for `BuildContext` but Effective Dart recommends `context`
- `auth`, `config` — real words in common use
- `bloc` — fine as a class suffix (`LoginBloc`); flag as a standalone variable

---

### Rule 5 — Document public APIs with clear comments

**Scope**

| Zone | Directories | Treatment |
|---|---|---|
| Shared | `lib/services/`, `lib/utils/`, `lib/extensions/`, `lib/widgets/`, `lib/core/`, `lib/foundation/`, `lib/providers/`, `lib/navigator/`, `lib/config/`, `lib/constants/`, `lib/event_bus/`, `lib/ttp/` | Full rule applies |
| Feature | `lib/screens/` | Lighter touch — only flag if genuinely non-obvious |

**Format:** Use `///` (not `//`, not `/** */`). Reference symbols with `[SymbolName]`.

**Step 1 — Always skip (never flag):**
- Private members (leading `_`)
- Test files (`test/**`, `*_test.dart`, `integration_test/**`)
- Widget state classes (`_FooState`) and `*State` plain data holders (e.g., `LoginState`, `SettingState`)
- Trivial overrides: `build`, `dispose`, `toString`, `==`, `hashCode`, `createState`
- Generated files (`*.g.dart`, `*.freezed.dart`, etc.)

**Step 2 — Skip if method is obviously self-explanatory (all must be true):**
- Body is ≤ 3 lines, no `async`/`await`
- No dependency calls (`_repository`, `_service`, `_dio`, `_storage`, `http`, `SharedPreferences`, etc.)
- No `try/catch`, no `throw`
- Body is a simple field access or single delegation — regardless of return type

```dart
void clear() => _cache.clear();      // obvious — skip
bool get isEmpty => _items.isEmpty;  // obvious — skip
User get currentUser => _user;       // obvious — skip
```

If **any** signal is missing → not obvious → proceed to Step 3.

**Step 3 — Flag:**

| Severity | When |
|---|---|
| **要修正** | Public class / mixin / extension / enum / typedef in shared zone with no `///` |
| **要修正** | Non-obvious public method in shared zone with no `///` |
| **要修正** | Top-level Riverpod provider in `lib/providers/` with no `///` (providers inside `lib/screens/` → skip) |
| **要修正** | Existing `///` on a public method whose **logic changed** — new/removed `throws`, changed return contract, added/removed parameters — and the doc no longer reflects the new behavior |
| **検討** | Non-obvious public method in `lib/screens/` with no `///` |
| **検討** | Doc comment that just restates the name (`/// Gets the user.` on `getUser()`) |

**Analyzing logic changes in existing docs (applies to shared zone only):**

When the diff modifies a public method that already has `///`, compare the existing doc against the new code:
- New exception added → doc must list it under a `/// Throws` line
- Parameter added, removed, or semantically changed → doc must reflect the new signature
- Return contract changed (e.g., now returns `null` on a new condition) → doc must describe the new contract
- Internal restructuring with no behavioral change → no flag needed

**Example:**

```dart
// 検討 — restates the name, no useful info
/// Fetches the user.
Future<User> fetchUser(String id) async { /* ... */ }

// Good — behavior, edge cases, throws
/// Fetches a [User] by [id] from the remote API.
/// Throws [NotFoundException] if the user does not exist.
/// Throws [NetworkException] on connectivity failure.
Future<User> fetchUser(String id) async { /* ... */ }

// Good — Riverpod provider in lib/providers/
/// Provides the current authentication state.
/// Automatically invalidated when the session token changes.
final authStateProvider = StateNotifierProvider<AuthController, AuthState>(
  (ref) => AuthController(ref),
);
```

---

### Rule 6 — No missing newline at end of file (for new or modified endings)

**When to flag:** only when the current PR's diff is responsible for the missing newline — that is, when a diff hunk ends with the git marker:

```
\ No newline at end of file
```

This naturally covers two cases:
- A **newly created file** (all lines are `+`) that has no trailing newline.
- **Existing code modified at the end of a class/file** — the last line of the file appears in the diff and has no trailing newline.

**Do NOT flag** a file where the author only changed the middle — if the last line is not part of any `+` hunk in the diff, the marker will not appear and it is out of scope for this PR.

**Severity:** 要修正 — causes spurious diff noise in future changes and breaks POSIX tools.

**Fix:** add one newline character at the very end of the file.

---

### Rule 7 — Spec / logic consistency

Check that the logic is complete and handles all expected cases. Apply to both `+` lines and surrounding context read from the full file.

**Flag:**

- **Incomplete `switch` / `if-else`:** a `switch` on an enum with no `default` and missing cases; an `if` that handles the success path but ignores the failure path entirely
- **Unhandled `null` / empty:** a value that may be `null` used without null check; a `List` iterated without checking `isEmpty`; optional chaining (`?.`) used but the `null` case produces no visible fallback in the UI
- **Missing edge cases:** `0`, negative numbers, empty strings, extremely large values — when the domain makes these plausible inputs
- **Ambiguous fallback order:** when multiple boolean states can be true simultaneously (e.g., `isLoading && hasError`), flag if the priority order is unclear or undocumented

**Don't flag:**
- Hypothetical edge cases with no evidence they can occur given the code's callers
- Cases already guaranteed by the framework (e.g., `AsyncValue.when` in Riverpod covers loading / data / error exhaustively)

**Severity:**
- `+` lines with a clearly reachable gap → **要修正**
- Existing (non-`+`) code or uncertain gaps → **検討**

---

### Rule 8 — UI state coverage

Check that every widget or screen that fetches data handles all four display states in code: **loading**, **success/data**, **empty**, and **error**.

This is a static code check — verify by reading the widget's `build` method and state logic, not by running the app.

**Flag:**

- **Missing state branch:** a widget uses `AsyncValue` / `FutureBuilder` / manual `isLoading` flag but has no visible handling for one of the four states
  - `AsyncValue.when` with no `error:` or no `loading:` parameter
  - `if (isLoading) Spinner()` with no `else` → success renders on top of loading
  - Data displayed with no empty-list check → empty `ListView` shows nothing with no feedback
- **Conflicting states:** `isLoading && hasError` both true with no priority — the UI renders the wrong thing
- **Stuck loading:** an async operation sets `isLoading = true` but only clears it on success, not on error → infinite spinner on failure

**Don't flag:**
- Cases where the framework guarantees exhaustive handling (e.g., `AsyncValue.when` with all three named parameters present)
- Loading shimmer or skeleton screens intentionally shown during transitions
- Flicker, animation timing, or back-navigation behavior — those require runtime observation and cannot be verified statically

**Severity:**
- Missing state branch in `+` lines → **要修正**
- Ambiguous or hard-to-reach state gap in existing code → **検討**

---

## Severity

Two levels — consistent with `pre-pr-review`:

| Level | Examples |
|---|---|
| **要修正 (Must fix)** | Wrong casing, PascalCase file name, dead commented-out code, unused import, debug `print`, `HTTPClient`-style acronym, undocumented public class/service/utility in shared zone, missing EOF newline, unreachable switch branch in `+` lines, missing UI state branch in `+` lines |
| **検討 (Consider)** | Borderline abbreviations (`auth`, `config`, `ctx`), names that could be improved, missing doc on a screen-specific non-obvious method, doc that restates the name, logic/UI state gaps in existing (non-`+`) code |

When in doubt, prefer **検討** over **要修正**. Non-`+` line issues are always **検討** at most.

---

## Output format

```markdown
# Convention audit

**Scope:** <e.g. "5 Dart files (2 generated files skipped)">
**Base branch:** <branch>
**Result:** N 要修正 · N 検討

## 要修正 (Must fix)

- **[`lib/services/auth_service.dart:12`](lib/services/auth_service.dart#L12)** — Rule 1 (class naming). `class authService` → `class AuthService`.
- **[`lib/services/auth_service.dart:34`](lib/services/auth_service.dart#L34)** — Rule 2 (dead code). Unused import `package:flutter/cupertino.dart`.

## 検討 (Consider)

- **[`lib/screens/login/login_controller.dart:8`](lib/screens/login/login_controller.dart#L8)** — Rule 3 (meaningful names). `final data = await fetchProfile()` → `userProfile`.
- **[`lib/services/auth_service.dart:58`](lib/services/auth_service.dart#L58)** — Rule 7 (spec/logic). Existing code: `switch` on `AuthStatus` has no `default` — consider adding a fallback case.

## ✓ Clean rules

<Rules with no violations.>
```

If there are zero violations, say so plainly.

## What to avoid

- **Don't flag non-`+` lines as 要修正** — existing code issues are 検討 at most.
- **Don't add rules the team didn't ask for** — no `dart format`, no `prefer_const_constructors`, no import-order preferences.
- **Don't review generated files.**
- **Don't be dogmatic** — use 検討 for `auth`, `config`, `ctx`, `ref`.
- **Don't restate the full rule text** — a short reference like "Rule 4 (abbreviations)" is enough.
- **Don't reformat code** — show short snippets to locate the issue only.
- **Don't grep the whole project** — only analyze files present in the diff.
