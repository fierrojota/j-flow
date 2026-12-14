# Stack reference · mobile

What the `mobile` layer is built with and the rules it follows. `/j-flow-build` reads this file when that layer has tasks in `tasks.json`, and only then.

Read with it: `.specs/.conventions/mobile.md` (what this repo already does — observed state, never instructions), the `technical-spec.md` sections Mobile (widget tree, state, navigation), the layer's tasks in `tasks.json`, and `references/code-style.md`.

`DESIGN.md` is required: map its color tokens to `AppTheme.light()` / `AppTheme.dark()` in `apps/mobile/lib/core/theme/`, and look at `apps/mobile/lib/core/` for the theme, widgets and navigation that already exist. Never hardcode colors, fonts or paddings: derive them from the theme.

## Stack

- **Language**: Dart (null-safe)
- **State**: Riverpod (`flutter_riverpod` + `riverpod_annotation`)
- **Navigation**: GoRouter
- **HTTP**: Dio with interceptors for auth token refresh
- **Testing**: `flutter_test` (unit + widget), `integration_test` (flow tests)
- **Catalog**: Widgetbook 3

## mobile Layer Responsibilities

For each feature slice:
1. API service class (Dio-based, strongly typed)
2. Riverpod providers/notifiers
3. Screens and reusable widgets
4. Widget unit tests (`flutter_test`)
5. Integration test for the main user flow (`integration_test`)
6. Widgetbook entries for reusable widgets

## Widgetbook Entry Pattern

```dart
// widgetbook/lib/widgets/{widget_name}.dart
import 'package:widgetbook/widgetbook.dart';
import 'package:app/widgets/{widget_name}.dart';

WidgetbookComponent get {widgetName}Component => WidgetbookComponent(
  name: '{WidgetName}',
  useCases: [
    WidgetbookUseCase(
      name: 'Default',
      builder: (context) => {WidgetName}(/* required props */),
    ),
  ],
);
```

## Rules

- Every public widget has a Widgetbook entry
- Every Riverpod provider has a unit test with `ProviderContainer`
- No `dynamic` type
- Screens use GoRouter for navigation — no `Navigator.push` directly
- API models are separate from UI models (use mapper functions)
