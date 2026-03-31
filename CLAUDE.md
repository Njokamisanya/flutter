# CLAUDE.md — Flutter SDK Repository Guide

This file provides AI assistants with a comprehensive orientation to the Flutter SDK
repository: its structure, conventions, workflows, and critical rules to follow.

---

## What This Repository Is

This is the **official Flutter SDK monorepo** — Google's open-source cross-platform UI
framework written in Dart. It is **not** a single application but a collection of ~78
packages forming the core framework, CLI tooling, test infrastructure, and example apps.

---

## Repository Layout

```
flutter/
├── bin/                      # CLI entry points (flutter, dart wrappers)
├── packages/                 # Core framework packages
│   ├── flutter/              # Main framework library (~50MB)
│   ├── flutter_test/         # Test utilities for Flutter apps
│   ├── flutter_tools/        # `flutter` CLI implementation (~60MB)
│   ├── flutter_driver/       # Integration/driver test framework
│   ├── flutter_localizations/# Internationalization support
│   ├── flutter_goldens/      # Golden image testing with Skia Gold
│   ├── flutter_web_plugins/  # Web platform plugin support
│   └── integration_test/     # Integration testing package
├── dev/                      # Internal development tools
│   ├── benchmarks/           # Performance benchmark apps
│   ├── bots/                 # CI test orchestration scripts
│   ├── integration_tests/    # Platform integration tests (36+ dirs)
│   └── tools/                # Utility scripts
├── examples/                 # Sample Flutter applications
├── docs/                     # In-repo documentation
├── engine/                   # Flutter engine (C++) submodule reference
├── third_party/              # External dependencies
├── .github/                  # GitHub Actions workflows, templates
├── .ci.yaml                  # Main CI configuration (Google Cocoon infra)
├── pubspec.yaml              # Workspace root (Dart workspace monorepo)
├── analysis_options.yaml     # Strict Dart analyzer rules (100+ lint rules)
└── dartdoc_options.yaml      # API documentation generation config
```

---

## Core Framework Structure (`packages/flutter/lib/`)

The framework is layered bottom-up:

```
Material/Cupertino (material.dart, cupertino.dart)  ← High-level UI
         ↑
  Widgets (widgets.dart)                             ← Widget framework
         ↑
  Rendering (rendering.dart)                         ← Layout & paint
         ↑
  Foundation (foundation.dart)                       ← Core primitives
         ↑
  Services (services.dart)                           ← Platform channels
         ↑
  Flutter Engine (C++)                               ← GPU, text, input
```

**Public API exports** (each file re-exports from `src/` subdirectories):

| File | Responsibility |
|------|---------------|
| `foundation.dart` | ChangeNotifier, diagnostics, binding, assertions |
| `animation.dart` | Controllers, tweens, curves, simulations |
| `painting.dart` | Colors, decorations, image providers, text styles |
| `gestures.dart` | Touch recognition, drag, tap, scroll detectors |
| `rendering.dart` | RenderObject, RenderBox, layout protocol |
| `scheduler.dart` | Frame scheduling, vsync, timers |
| `semantics.dart` | Accessibility tree, SemanticsNode |
| `services.dart` | Platform channels, asset bundles, clipboard |
| `widgets.dart` | All high-level widgets (main public API) |
| `material.dart` | Material Design 3 component library (187+ files) |
| `cupertino.dart` | iOS-style component library |

---

## Development Workflows

### Running Flutter CLI (locally)

```bash
# Use the local flutter binary directly
./bin/flutter --version
./bin/flutter analyze
./bin/flutter test
./bin/flutter build apk
```

### Running Tests

```bash
# Unit tests for a specific package
cd packages/flutter
dart test

# Widget tests (requires Flutter test runner)
./bin/flutter test packages/flutter/test/

# Specific test file
./bin/flutter test packages/flutter/test/material/button_test.dart

# Enable leak tracking (optional)
LEAK_TRACKING=true ./bin/flutter test

# Run with a specific tag
dart test --tags reduced-test-set
```

### Running the Analyzer

```bash
# Analyze the whole repo
./bin/flutter analyze --watch

# Analyze a specific package
dart analyze packages/flutter/
```

### Formatting

```bash
# Format all Dart files
dart format .

# Check formatting without modifying files
dart format --output=none --set-exit-if-changed .
```

### Running CI Bots Locally

```bash
# Run the test bot script
dart dev/bots/test.dart
```

### Golden Tests (Skia Gold)

Golden image tests compare widget screenshots pixel-by-pixel. On CI they post to
Skia Gold. Locally:

```bash
# Update local golden files
./bin/flutter test --update-goldens packages/flutter/test/material/
```

---

## Code Style & Conventions

### Line Length

**100 characters** (set in `analysis_options.yaml`). The Dart formatter uses this width.

### Naming

| Element | Convention | Example |
|---------|-----------|---------|
| Classes, types, enums | `PascalCase` | `StatefulWidget`, `ThemeData` |
| Methods, variables, params | `camelCase` | `buildContext`, `onPressed` |
| Private members | `_camelCase` | `_controller`, `_buildChild` |
| Constants | `camelCase` or `kPascalCase` | `kDefaultFontSize`, `Colors.blue` |
| Files | `snake_case` | `app_bar.dart`, `text_button.dart` |
| Test files | `<name>_test.dart` | `app_bar_test.dart` |

### Widget Class Pattern

```dart
// Prefer const constructors; use super.key; required named params
class MyWidget extends StatelessWidget {
  const MyWidget({
    super.key,
    required this.label,
    this.onPressed,
  });

  final String label;
  final VoidCallback? onPressed;

  @override
  Widget build(BuildContext context) {
    return TextButton(
      onPressed: onPressed,
      child: Text(label),
    );
  }
}
```

### StatefulWidget Pattern

```dart
class MyStatefulWidget extends StatefulWidget {
  const MyStatefulWidget({super.key});

  @override
  State<MyStatefulWidget> createState() => _MyStatefulWidgetState();
}

class _MyStatefulWidgetState extends State<MyStatefulWidget> {
  int _count = 0;

  @override
  Widget build(BuildContext context) {
    return Text('Count: $_count');
  }
}
```

### Documentation Comments

All public API members **must** have `///` dartdoc comments:

```dart
/// A button that displays a [label] and calls [onPressed] when tapped.
///
/// Example:
///
/// ```dart
/// MyButton(
///   label: 'Click me',
///   onPressed: () => print('Tapped'),
/// )
/// ```
class MyButton extends StatelessWidget { ... }
```

### Type Safety Rules

- **No `dynamic`** — use `Object`, `Object?`, or a specific type
- Explicit null handling required — no implicit nullability
- Use `late` only for fields that are definitely initialized before use
- `assert()` for invariants that should never fail in production
- Prefer `final` over `var`; avoid mutation where possible

### Import Order

```dart
// 1. dart: imports
import 'dart:async';
import 'dart:math';

// 2. package: imports
import 'package:flutter/material.dart';
import 'package:flutter/widgets.dart';

// 3. Relative imports
import '../utils/helpers.dart';
import 'my_widget.dart';
```

### Lint Rules

The `analysis_options.yaml` enables **strict mode** plus 100+ individual rules.
Key rules to be aware of:

- `strict-casts`, `strict-inference`, `strict-raw-types` — enabled
- `avoid_dynamic_calls` — do not call methods on dynamic
- `always_use_package_imports` — use `package:` not relative imports in public API
- `require_trailing_commas` — trailing commas on multi-line constructs
- `avoid_print` — use `debugPrint` or `FlutterError.reportError`
- `use_super_parameters` — always use `super.key` etc.

---

## Testing Conventions

### Test File Location

Test files mirror the source structure:

```
packages/flutter/lib/src/material/app_bar.dart
                   →
packages/flutter/test/material/app_bar_test.dart
```

### Test Patterns

```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  group('MyWidget', () {
    testWidgets('renders label correctly', (WidgetTester tester) async {
      await tester.pumpWidget(
        const MaterialApp(
          home: MyWidget(label: 'Hello'),
        ),
      );

      expect(find.text('Hello'), findsOneWidget);
    });

    testWidgets('calls onPressed when tapped', (WidgetTester tester) async {
      bool tapped = false;
      await tester.pumpWidget(
        MaterialApp(
          home: MyWidget(
            label: 'Tap',
            onPressed: () => tapped = true,
          ),
        ),
      );

      await tester.tap(find.byType(MyWidget));
      expect(tapped, isTrue);
    });
  });
}
```

### Key Test APIs

| API | Purpose |
|-----|---------|
| `testWidgets(...)` | Widget tests (always use for UI) |
| `test(...)` | Unit tests (non-UI logic) |
| `tester.pumpWidget(...)` | Mount a widget tree |
| `tester.pump()` | Advance the clock by one frame |
| `tester.pumpAndSettle()` | Run frames until idle |
| `find.text(...)` | Find widgets by text |
| `find.byType(T)` | Find widgets by type |
| `find.byKey(key)` | Find widgets by key |
| `tester.tap(finder)` | Simulate a tap |
| `tester.drag(finder, offset)` | Simulate a drag |
| `expect(actual, matcher)` | Assert a condition |

### Test Tags

Defined in `dart_test.yaml`:
- `reduced-test-set` — fast tests for quick validation
- Tests are run with shuffling disabled by default (`no-shuffle`)

### Leak Tracking

Set `LEAK_TRACKING=true` to enable memory leak detection (uses `leak_tracker`
package). This is optional but recommended for new widget tests.

---

## Key Dependencies

```yaml
# Dart SDK requirement
sdk: ^3.9.0-0

# Core runtime deps
characters: for Unicode grapheme cluster support
collection: for collection utilities (ListQueue, etc.)
vector_math: for 3D math (matrix/vector transforms)
meta: for annotations (@immutable, @visibleForTesting)
material_color_utilities: for Material You color generation

# Testing
flutter_test: main testing package (wraps test package)
leak_tracker_flutter_testing: memory leak detection in tests

# Linting / analysis
flutter_lints: recommended lints for Flutter projects
lints: underlying Dart lints
```

---

## Architecture Decisions & Patterns

### Composition over Inheritance

Flutter widgets are composed, not inherited. Prefer building complex widgets from
simpler ones rather than subclassing widget classes.

### InheritedWidget for Tree-wide State

Use `InheritedWidget` (and higher-level `InheritedNotifier`, `Provider`) to pass data
down the widget tree without threading it through constructors.

### Immutable Configuration, Mutable State

- `Widget` subclasses should be `@immutable` with `const` constructors
- Mutable state lives only in `State<T>` subclasses
- `RenderObject` holds mutable state for layout/paint

### Two-Phase Layout

Layout uses a constraint-passing protocol:
1. Parent passes `BoxConstraints` down to children
2. Children report their `Size` back up
No child can exceed parent constraints. Use `LayoutBuilder` to read parent constraints.

### Key Usage

Provide explicit `Key`s for:
- Items in lists (`ListView.builder`, etc.) — use `ValueKey`
- Widgets that must persist state across reparenting — use `GlobalKey`
- Test targets — use `Key('my_widget')` for `find.byKey`

---

## CI/CD Pipeline

### Infrastructure

Flutter uses **Google Cocoon** (not standard GitHub Actions) for most CI. Configuration
is in `.ci.yaml` (215KB+). GitHub Actions (`.github/workflows/`) handle secondary tasks:

| Workflow | Purpose |
|----------|---------|
| `coverage.yml` | Code coverage reporting |
| `labeler.yml` | Automated PR label assignment |
| `easy-cp.yml` | Cherry-pick automation for release branches |
| `tool-test-general.yml` | General flutter_tools tests |

### Active Branches

CI runs on `master` and release candidate branches:
`flutter-<major>.<minor>-candidate.<patch>`

### Test Sharding

Large test suites are split across shards by platform:
- Linux (default unit tests)
- Android emulator
- iOS simulator
- macOS (desktop)
- Windows (desktop)

---

## Packages Overview

| Package | Purpose |
|---------|---------|
| `flutter` | Core framework (widgets, material, cupertino, rendering) |
| `flutter_test` | Widget testing utilities |
| `flutter_tools` | `flutter` CLI (create, run, build, analyze, test) |
| `flutter_driver` | Automated integration test driver |
| `flutter_localizations` | i18n for Material/Cupertino widgets |
| `flutter_goldens` | Golden screenshot tests via Skia Gold |
| `flutter_web_plugins` | Web platform plugin registration |
| `integration_test` | End-to-end integration testing |

---

## Contributing Guidelines

See `CONTRIBUTING.md` for full details. Summary:

1. **Sign the CLA** before any contribution is merged
2. **Open an issue** before large features or breaking changes
3. **Write tests** — all new code must have test coverage
4. **Write dartdocs** — all public APIs must be documented
5. **Run the analyzer** — `dart analyze` must be clean
6. **Format code** — `dart format .` must produce no diffs
7. **PR checklist** — fill in the PR template fully
8. **Breaking changes** — require explicit approval and migration guide

### Commit Messages

Use imperative mood, present tense, no period:
```
Add Material 3 color scheme support
Fix RenderTable division by zero in intrinsic size
Roll Dart SDK to 3.11.0
```

---

## Common Pitfalls to Avoid

1. **Do not use `dynamic`** — the analyzer will catch this; use typed alternatives
2. **Do not skip trailing commas** — required by linting rules on multi-line constructs
3. **Do not use `print()`** — use `debugPrint()` or `FlutterError.reportError()`
4. **Do not omit `const`** — use `const` constructors wherever possible
5. **Do not write relative imports** for public library files — use `package:` imports
6. **Do not exceed 100 characters per line**
7. **Do not add public API without dartdoc** — `public_member_api_docs` lint is enabled
8. **Do not create tests without `testWidgets`** for widget tests — use `test()` only for
   pure Dart unit tests
9. **Do not ignore memory leaks** — use `addTearDown(tester.binding.postTest)` in tests
10. **Do not break the layered architecture** — lower layers must not import upper layers
    (e.g., `foundation` must not import `material`)

---

## Quick Reference: File Patterns

| Task | Where to look |
|------|--------------|
| Add a new Material widget | `packages/flutter/lib/src/material/` |
| Add a new Cupertino widget | `packages/flutter/lib/src/cupertino/` |
| Fix a rendering bug | `packages/flutter/lib/src/rendering/` |
| Modify a gesture recognizer | `packages/flutter/lib/src/gestures/` |
| Add a platform service | `packages/flutter/lib/src/services/` |
| Fix the `flutter` CLI | `packages/flutter_tools/lib/src/` |
| Add a widget test | `packages/flutter/test/<layer>/` |
| Add an integration test | `dev/integration_tests/` |
| Update linting rules | `analysis_options.yaml` |
| Add a benchmark | `dev/benchmarks/` |
