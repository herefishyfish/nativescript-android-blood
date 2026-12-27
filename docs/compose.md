# Jetpack Compose in Blood

`nativescript-android-blood` binds directly to Jetpack Compose bytecode on Android with no Kotlin source files, no Compose compiler plugin, and no JavaScript runtime.

## How it works

1. **Static metadata (`ns-metadata.gradle` + `ns-android-metadata`):**
   Gradle inspects the Android SDK and Compose AARs (`runtime`, `ui`, `foundation`, `foundation-layout`, `material3`, `activity-compose`) and records four Compose-specific facts in `nsClassFacts.tsv`:
   - `CF` — `@Composable` functions, their `$changed` / `$default` bitmasks, and Kotlin parameter names.
   - `KA` — Kotlin value-class mangled method names (such as `padding-VpY3zN4`, `measure-3p2s80s`, `drawRect-n-J9OG0`).
   - `ME` — `Modifier` extension functions across Compose packages.
   - `ST` — `@Stable` / `@Immutable` class stability markers used for smart skipping.
2. **Code generation (`ns-android-bindgen` + `ns-sbg-emit` + ASM):**
   `ns-blood-gen` scans your `.blood` sources and generates:
   - Typed bindings (`src/gen/bindings.blood`) including the `compose` prelude, `Modifier` extensions, and `*Opts` structs with field defaults.
   - JNI dispatch and `@java.compose` restart proxies (`src/gen/dispatch.blood`).
   - Java and ASM proxy classes (`com.tns.gen.**`) annotated with `@FastNative`, including proxies for Kotlin-mangled overrides (`measure-3p2s80s`, `draw`) and multi-interface implementations (`@java.implements`).
   - R8 keep rules (`ns-keep-rules.pro`) so release builds with `minifyEnabled = true` keep every bound class and proxy intact.
3. **Implicit `Composer` via Blood's service system:**
   Instead of a Kotlin compiler plugin rewriting every function to thread `$composer` and `$changed`, `compose.Scope` is a Blood `service` bundled with `Jni` into `compose.Ui = { ns.android.runtime.Jni, compose.Scope }`. Every `@java.compose` entry point provides `compose.Scope.Live(composer, dirty)`, so composables declare `needs { compose.Ui }` and omit `Composer` parameters completely.

## Quickstart

```blood
namespace my_app

@java.extend("androidx.activity.ComponentActivity")
@java.override(on_create: "never")
pub struct MainActivity {}

pub fn MainActivity.default() -> MainActivity { MainActivity {} }

pub fn MainActivity.on_create(
    _act: MainActivity,
    this: androidx.activity.ComponentActivity,
    state: Option<android.os.Bundle>,
) needs { ns.android.runtime.Jni } fails { ns.android.runtime.JavaError } {
    MainActivity.super_on_create(this, state)?
    let count = compose.int_state(0)?
    compose.set_content(this, CounterScreen { count }.into_content()?)?
}

@java.compose
pub struct CounterScreen {
    pub count: androidx.compose.runtime.MutableIntState,
}

pub fn CounterScreen.render(me: CounterScreen) needs { compose.Ui } fails { ns.android.runtime.JavaError } {
    let page = compose.fill_max()?
        .background_color(compose.color(0xFF090909u32))?
        .system_bars_padding()?
        .padding_hv(20.0, 20.0)?

    compose.column(page) {
        compose.text("Count: ${me.count.get()?}", compose.color(0xFFF2F2F2u32), 20.0)?
        compose.spacer(12.0)?
        compose.row_between(compose.fill_w()?) {
            compose.button("ADD +1", compose.color(0xFFDC1F3Au32), compose.color(0xFFF2F2F2u32), compose.inc(me.count)?)?
            compose.button("RESET", compose.color(0xFF2A2A30u32), compose.color(0xFFF2F2F2u32), compose.set_int(me.count, 0)?)?
        }?
    }?
}
```

## `@java.compose` components

Mark a `pub struct` with `@java.compose` and define `pub fn MyComp.render(me: MyComp) needs { compose.Ui } fails { ns.android.runtime.JavaError }` (explicit `(me, composer)` and `(me, composer, changed)` signatures are also supported).

`ns-android-bindgen` emits:

- **Restart & skip protocol:** `startRestartGroup(fnv1a_key)` → per-field `c.changed(...)` checks (respecting `@Stable` vs instance equality) → `skipToGroupEnd()` when unchanged → `tryEndRestartGroup()?.updateScope(restart)`.
- **Auto-pinned Java fields:** Any bound Java wrapper field on a `@java.compose`, `@java.lambda`, or `@java.extend` struct (such as `MutableIntState`, `State`, `ProvidableCompositionLocal`, `ComponentActivity`, or `Paint`) is automatically promoted to a JNI `GlobalRef` when boxed into Java and deleted when released. No manual `GlobalRef` or `u64` handle boilerplate is needed.
- **Call methods:**
  - `comp.emit()?` — checks each field against the SlotTable and skips recomposition automatically when unchanged.
  - `comp.emit_static()?` — passes Compose's `STATIC_MASK` (`0b010` per field) to skip even the per-field SlotTable comparisons when inputs are constants.
  - `comp.emit_changed(bits)?` — forwards `$changed` bits from a parent using `compose.forward(from_slot, to_slot)`.
  - `comp.into_content()?` — returns a `kotlin.jvm.functions.Function2` ready for `compose.set_content(activity, ...)` or `Composition.set_content(...)`.

## `compose` prelude reference

Generated automatically whenever `compose.*` or `@java.compose` is used:

### Context & skipping
- `compose.Scope` (service) / `compose.Ui` (bundle `{ ns.android.runtime.Jni, compose.Scope }`)
- `compose.composer()` — current `Composer`
- `compose.changed()` — current `$changed` dirty bitmask
- `compose.forward(from_slot, to_slot)` — forwards a 3-bit parameter stability state to a child composable

### Inline containers (zero `@java.lambda`, zero JNI callback per container)
All containers take a Blood second-class trailing closure `() -> () fails E` and emit directly through `Composer.start_layout_node` / `end_node`:
- `compose.column(mod) { ... }` / `compose.column_spaced(mod, dp) { ... }`
- `compose.row(mod) { ... }` / `compose.row_between(mod) { ... }` / `compose.row_spaced(mod, dp) { ... }`
- `compose.box_(mod) { ... }` / `compose.box_centered(mod) { ... }`
- `compose.card(mod, bg_color, corner_dp, pad_h, pad_v) { ... }`
- `compose.layout(mod, measure_policy) { ... }`
- `compose.provide_local(local.provides_str(v)?) { ... }` — calls `Composer.startProvider` / `endProvider` inline

### Widgets, state & actions
- `compose.text(str, color, sp)` / `compose.text_changed(...)` / `compose.text_mod(...)`
- `compose.button(label, bg_color, text_color, on_click)`
- `compose.spacer(dp)` / `compose.spacer_w(dp)` / `compose.divider(color, thickness_dp)`
- `compose.android_view(factory, mod)` — embeds any native `android.view.View` inside Compose
- `compose.int_state(i32)` / `compose.float_state(f32)` / `compose.derived_state(calc)` / `compose.static_local(default)`
- `compose.remember_int(i32)` / `compose.remember_float(f32)` / `compose.remember_derived(calc)` / `compose.remember_scroll()`
- `compose.local(loc)` / `compose.local_str(loc)` / `compose.local_i32(loc)`
- `compose.inc(st)` / `compose.dec(st)` / `compose.add_int(st, delta)` / `compose.set_int(st, val)` / `compose.toggle_int(st)` — remembered `Function0` actions backed by a shared `NsIntAction` proxy (zero per-button `@java.lambda` structs)
- `MutableIntState.get()` / `.set(v)` / `.add(delta)` and `MutableFloatState.get()` / `.set(v)`

### Zero-JNI value packers & `Modifier` helpers
Pure Blood bit-packers matching Compose's inline `@JvmInline value class` encodings (zero JNI calls):
- `compose.color(0xFFDC1F3Au32)` — packs ARGB into Compose `Color` (`Long`)
- `compose.sp(14.0)` / `compose.em(1.2)` — packs `TextUnit` (`Long`)
- `compose.offset(x, y)` / `compose.size(w, h)` / `compose.size_w(packed)` / `compose.size_h(packed)`
- `compose.mod()` / `compose.fill_w()` / `compose.fill_max()`
- `Modifier.fill_max_size()` / `.fill_max_width()` / `.fill_max_height()` / `.padding_hv(h, v)` / `.background_color(c)` / `.background_rounded(c, r)` / `.vertical_scroll_default(scroll)` / `.on_click(fn0)`

## Direct Compose internals

For advanced layout, drawing, and custom host trees, see [`examples/compose-internals-lab/src/lab.blood`](../examples/compose-internals-lab/src/lab.blood):

- **Custom `MeasurePolicy`:** `@java.extend("androidx.compose.ui.layout.MeasurePolicy")` + `@java.override(measure: "never")`. Bindgen resolves `measure-3p2s80s` automatically via `KA` and emits an ASM `@FastNative` proxy. Pair with `compose.layout(mod, policy) { ... }` and `scope.layout_simple(w, h, placer)`.
- **Dual-interface `Modifier.Node`:** Subclass `androidx.compose.ui.Modifier$Node` and implement both layout and draw nodes on one struct:
  ```blood
  @java.extend("androidx.compose.ui.Modifier$$Node")
  @java.implements("androidx.compose.ui.node.LayoutModifierNode, androidx.compose.ui.node.DrawModifierNode")
  @java.override(measure: "never", draw: "never")
  pub struct BloodFrameNode { pub metrics: u64 }
  ```
  `DrawScope.rect(...)` and `DrawScope.line(...)` invoke Compose's mangled `drawRect` / `drawLine` through cached JNI slots.
- **Standalone `Recomposer` + `Applier<View>`:** Boot `AndroidUiDispatcher.Companion()?.get_main()?` + `Recomposer.new(ui_ctx)` + `BuildersKt.launch` directly from Blood and drive a custom `@java.extend("androidx.compose.runtime.Applier")` over native Android `ViewGroup` / `TextView` nodes.

## Mixing Compose with direct Android JNI

Any Android SDK API can be called right next to Compose code, or embedded as a live `android.view.View` via `compose.android_view`. For an example combining a Wave 5 Compose screen with an API 33+ GPU fragment shader (`android.graphics.RuntimeShader`) gated by `provide { android.api.Check33 }`, see [`examples/hello-blood-compose/src/demo_shader.blood`](../examples/hello-blood-compose/src/demo_shader.blood).

## Building the Compose examples

Run from `android-host/` (use `./gradlew` on Linux/macOS or `.\gradlew.bat` on Windows):

```powershell
# 10-demo BLOOD Compose + JNI showcase (debug or R8-shrunk release)
.\gradlew.bat :app:assembleRelease `
    "-PbloodPackage=hello_blood_compose" `
    "-PbloodAppDir=examples/hello-blood-compose" `
    "-PbloodMainActivity=com.tns.gen.androidx.activity.ComponentActivity_MainActivity" `
    "-PbloodAppId=dev.blooddroid.compose" `
    "-PbloodAppLabel=BLOOD Compose"

# Compose Internals Lab (skipping, DerivedState, CompositionLocal, MeasurePolicy, Modifier.Node, Recomposer)
.\gradlew.bat :app:assembleRelease `
    "-PbloodPackage=compose_internals_lab" `
    "-PbloodAppDir=examples/compose-internals-lab" `
    "-PbloodMainActivity=com.tns.gen.androidx.activity.ComponentActivity_ComposeLabActivity" `
    "-PbloodAppId=dev.blooddroid.hello" `
    "-PbloodAppLabel=BLOOD"
```

`-PbloodAppId` and `-PbloodAppLabel` are optional and let you install all examples side-by-side on the same device.
