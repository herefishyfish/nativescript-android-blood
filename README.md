# nativescript-android-blood

Build Android apps — both classic Android Views and Jetpack Compose — in Blood with no JavaScript engine, no Kotlin, and no C code.

NativeScript publishes a metadata generator that describes every Android SDK class and Maven dependency class in three binary files. `ns-blood-gen` reads those files (plus static Compose/Kotlin metadata in `nsClassFacts.tsv`) and scans your Blood source code to generate typed Blood bindings, JNI proxy dispatch code, Java/ASM `@FastNative` proxy classes, and R8 keep rules.

This repository includes three runnable Android apps:

- [`examples/hello-blood-compose`](examples/hello-blood-compose/src/app.blood) — 10-demo Jetpack Compose + direct Android JNI showcase (drum sequencer with `AudioTrack`, 5-finger touch field, spring physics, CRT scope, 10k `LazyColumn`, device APIs, classic Views, accelerometer spirit level, system services, and an API 33+ `RuntimeShader` AGSL GPU shader).
- [`examples/compose-internals-lab`](examples/compose-internals-lab/src/lab.blood) — Wave 5 Compose internals lab proving `@java.compose` smart skipping, `DerivedState`, inline `CompositionLocal`, `compose.layout` + ASM `MeasurePolicy`, dual-interface `LayoutModifierNode` + `DrawModifierNode`, and a standalone `Recomposer` + `Applier<View>`.
- [`examples/hello-blood-activity`](examples/hello-blood-activity/src/app.blood) — Classic Android Views + Material 3 showcase with a custom ARM64 particle-physics `android.view.View`.

See [`docs/compose.md`](docs/compose.md) for the full Jetpack Compose guide (`@java.compose`, `needs { compose.Ui }`, inline containers, state actions, and direct Compose internals).

![Hello Blood running on a Pixel 7 next to app.blood](docs/hello-blood-x.png)

## Prerequisites

Install these tools before building:

- Blood `0.0.25` (`blood` on `PATH`, or `BLOOD_BIN` pointing to the binary).
- JDK 17 or 21, with `JAVA_HOME` set. Gradle 8.9 does not run on JDK 25.
- Android SDK platform 35 and NDK `27.3.13750724` (or another NDK from r26 onward), with `ANDROID_HOME` set.
- On Windows, Visual Studio Build Tools with the C++ desktop workload and Windows SDK libraries so Blood can link the host `ns-blood-gen.exe` tool. If `clang.exe` and `lld-link.exe` are not on `PATH`, `android-host/gradle/blood.gradle` falls back to the NDK copy of `clang.exe` and `ld.lld.exe` and discovers MSVC and Windows SDK `LIB` folders automatically.

Pass `-PandroidNdkVersion=<version>` to Gradle to select a different installed NDK version. Pass `-PbloodBin=<path>` to override the Blood compiler path.

## Build

Run the Gradle tasks from `android-host`.

On Linux or macOS:

```sh
cd android-host
./gradlew :app:assembleDebug
./gradlew :app:assembleRelease
```

On Windows PowerShell:

```powershell
cd android-host
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:assembleRelease
```

Gradle runs these steps in order:

1. `extractNsMetadataGenerator` downloads `@nativescript/android` from npm and verifies `android-metadata-generator.jar` against the SHA-256 hash in `android-host/gradle.properties`.
2. `generateNsMetadata` writes `treeNodeStream.dat`, `treeStringsStream.dat`, `treeValueStream.dat`, and `nsClassFacts.tsv` into `android-host/app/build/ns-metadata`.
3. `buildNsBloodGen` compiles `ns.blood.gen.main` into `android-host/build/ns-tools/ns-blood-gen` (`ns-blood-gen.exe` on Windows).
4. `generateNsBlood` scans `examples/hello-blood-activity/src` with `--min-sdk` set to `android.defaultConfig.minSdk` and writes `examples/hello-blood-activity/src/gen/bindings.blood`, `examples/hello-blood-activity/src/gen/dispatch.blood`, Java proxies under `android-host/app/build/generated/ns_sbg`, and R8 rules at `android-host/app/build/generated/ns_sbg_rules/ns-keep-rules.pro`.
5. `generateBloodRuntime` writes `com/tns/BloodRuntime.java`, which loads `libhello_blood_activity.so`, initializes the `JniCache` handle with `initCache()`, registers proxies by integer `typeId` with a `PhantomReference` cleaner thread, and exposes `cachePtr()` and `release(long)`.
6. `bloodBuildAndroid` stages `packages/ns-android-runtime` and `examples/hello-blood-activity` into `android-host/app/build/blood-workspace` and runs `blood build hello_blood_activity --target android-arm64 --emit cdylib --release` to write `android-host/app/src/main/jniLibs/arm64-v8a/libhello_blood_activity.so`.
7. The Android Gradle plugin compiles Java, runs R8 on release builds, and packages the APK under `android-host/app/build/outputs/apk`.

Release builds run R8 (`minifyEnabled = true`, `shrinkResources = true`) using the generated `ns-keep-rules.pro` and sign with the debug keystore so they install locally. Replace `signingConfig` in `android-host/app/build.gradle` before publishing.

Pass Gradle properties to build any example (or install multiple examples side-by-side with distinct package IDs):

```powershell
# BLOOD Compose (10-demo Compose + JNI showcase)
.\gradlew.bat :app:assembleRelease `
    "-PbloodPackage=hello_blood_compose" `
    "-PbloodAppDir=examples/hello-blood-compose" `
    "-PbloodMainActivity=com.tns.gen.androidx.activity.ComponentActivity_MainActivity" `
    "-PbloodAppId=dev.blooddroid.compose" `
    "-PbloodAppLabel=BLOOD Compose"

# BLOOD Views (classic Android Views + PhysicsView)
.\gradlew.bat :app:assembleRelease `
    "-PbloodPackage=hello_blood_activity" `
    "-PbloodAppDir=examples/hello-blood-activity" `
    "-PbloodMainActivity=com.tns.gen.android.app.Activity_MainActivity" `
    "-PbloodAppId=dev.blooddroid.views" `
    "-PbloodAppLabel=BLOOD Views"
```

## Run checks and tests without Android

Run these commands from the repository root:

```sh
blood check
blood lint
blood test
```

Those commands do not require Gradle or an Android SDK. They test against the metadata fixture in `packages/ns-android-metadata/tests/fixture`.

`examples/hello-blood-activity` is not listed in the root `workspace.blood` because its `src/gen/*.blood` files are gitignored. Blood checks every member of a workspace, so keeping the example out of the root workspace keeps `blood check` and `blood test` passing on a clean checkout. To run the example's unit tests after `generateNsBlood` and `bloodBuildAndroid` run, execute `blood test -k format_tap_label` inside `android-host/app/build/blood-workspace`.

## Repository layout

| Path | Responsibility |
| --- | --- |
| `packages/ns-android-metadata` | Parses `treeNodeStream.dat`, `treeStringsStream.dat`, `treeValueStream.dat`, and `nsClassFacts.tsv`. |
| `packages/ns-android-runtime` | Provides the `Jni` effect service, the `LiveJni` vtable layer, `JniCache`, UTF-16 conversion, and reference wrappers. |
| `packages/ns-sbg-emit` | Turns a proxy manifest into Java subclasses and interface implementations under `com.tns.gen`. |
| `packages/ns-android-bindgen` | Scans Blood source files, resolves Java overrides, and emits bindings, dispatch code, proxy manifests, and R8 rules. |
| `packages/ns-blood-gen` | CLI tool that loads metadata, runs `ns-android-bindgen`, and invokes `ns-sbg-emit`. |
| `examples/hello-blood-activity` | Classic Android Views + Material 3 showcase with a custom ARM64 particle-physics `View`. |
| `examples/hello-blood-compose` | 10-demo Jetpack Compose + direct Android JNI showcase (including AGSL `RuntimeShader`). |
| `examples/compose-internals-lab` | Compose internals lab (`@java.compose`, `compose.Ui`, ASM `MeasurePolicy` & `Modifier.Node`, standalone `Recomposer`). |
| `docs/compose.md` | Jetpack Compose guide and API reference for Blood. |
| `android-host` | Gradle project with `gradle/ns-metadata.gradle` and `gradle/blood.gradle`. |

## Write an app

Reference Android and Maven classes by their full dotted Blood path:

```blood
let label = android.widget.TextView.new(ctx)?
label.set_text("Hello from Blood")?
```

Blood reserves `view` and `self` as keywords. `ns-android-bindgen` appends an underscore to reserved Java package and member names, so `android.view` becomes `android.view_`.

Use the `@java.extend` and `@java.override` attributes from `ns-android-runtime` to subclass a Java class or implement an interface:

```blood
@java.extend("android.view.View.OnClickListener")
@java.override(on_click)
pub struct CountTaps {
	pub label: ns.android.runtime.WeakRef,
	pub taps: u32,
}

pub fn CountTaps.on_click(
	mut counter: CountTaps,
	button: android.view_.View,
) needs { ns.android.runtime.Jni } fails { ns.android.runtime.JavaError } {
	counter.taps += 1u32
}
```

Nested Java classes can be written with dotted names (`"android.view.View.OnClickListener"`) or raw strings (`r"android.view.View$OnClickListener"`). `@java.extend(class: "...")` is also accepted.

Add `pub fn TypeName.default() -> TypeName` when Java instantiates the proxy directly, as Android does for an `Activity`. For objects created in Blood, call `value.into_java()?` to allocate a `std.hot` handle and construct the Java proxy.

Void overrides call `super` before invoking Blood. Pass a mode or explicit JNI signature in `@java.override`, such as `@java.override(on_size_changed: "after")`, `@java.override(on_create: "never")`, or `@java.override(on_size_changed: "onSizeChanged(IIII)V|after")`. List all overrides for a struct in a single `@java.override(...)` attribute.

For each non-abstract override on a Java class, `ns-android-bindgen` emits a `TypeName.super_<method>(this, ...)` helper backed by JNI `CallNonvirtual*MethodA`. Set the override mode to `"never"` when you want to call `super_<method>` yourself or inspect a non-void return value from `super`.

Because Blood has no automatic superclass coercion, call generated helpers such as `this.as_context()` and `label.as_view()` when passing a subclass to a method that expects a base type.

Hold back-references from listeners to views with `WeakRef` (`label.downgrade()?`). A strong reference cycle between a view and its listener prevents both from being freed.

`LiveJni` caches global `jclass` references, `jmethodID` and `jfieldID` handles, the app `ClassLoader`, and `Build.VERSION.SDK_INT` in a process-wide `JniCache`. `ns-android-bindgen` assigns dense `u64` class and member slot indices to every generated binding call, `super_<method>` helper, and `into_java` constructor, and `ns_init_cache` sizes the cache arrays to match. Internal runtime lookups use fallback maps keyed by class and member name.

Generated proxies declare one `private static native` method per override (`n0`, `n1`, and so on) with unboxed parameter and return types. `ns-android-bindgen` emits one matching `@export` function per override with `enter_void`, `enter_bool`, `enter_i8`, `enter_u16`, `enter_i16`, `enter_i32`, `enter_i64`, `enter_f32`, `enter_f64`, or `enter_obj`, so callbacks cross JNI without argument arrays, method-name strings, or primitive boxing.

Generated proxies register themselves with `com.tns.BloodRuntime.registerInstance(typeId, this)`, which passes the integer `typeId` and `CACHE_PTR` to `initInstance` and tracks each proxy with a `PhantomReference` and a daemon `ReferenceQueue` cleaner thread instead of Java `finalize()`. Call `com.tns.BloodRuntime.release(proxy.__bloodHandle())` to release a proxy immediately. When `releaseInstance` runs, it invokes an optional `pub fn TypeName.on_release(mut item: TypeName)` hook (or non-`mut`), deletes every `WeakRef`, `GlobalRef`, `Option<WeakRef>`, and `Option<GlobalRef>` field on the struct, deletes the proxy `this_weak` reference, and retires the `std.hot` box.

`ns-blood-gen` accepts `--min-sdk <N>` (default `28`). When `nsClassFacts.tsv` records a `since` level above `min_sdk` for a class, method, field, or `super_<method>` helper, `ns-android-bindgen` adds `android.api.Api<N>` to the generated `needs` clause and calls `Api<N>.level()` at entry. Wrap calls to gated APIs with `android.api.Check<N>`:

```blood
let api_tag = try {
	provide { android.api.Check33 } {
		let _ = this.get_on_back_invoked_dispatcher()?
		"API 33+ verified"
	}
} catch {
	android.api.ApiUnavailable { .. } => "API 28-32"
	ns.android.runtime.JavaError.NullEnv
	| ns.android.runtime.JavaError.NullRef { .. }
	| ns.android.runtime.JavaError.Exception { .. }
	| ns.android.runtime.JavaError.Message { .. } => "API 28-32"
}
```

## Differences from nativescript-android-rust

This repository ports the architecture of `nativescript-android-rust` to Blood with five design differences:

- `packages/ns-android-runtime` models JNI calls through the Blood `Jni` effect service and implements the live vtable in the `LiveJni` layer over a sealed `extern service JniCall`. Unit tests swap in `MockJni` without a JVM.
- Proxy instances live in `std.hot` keyed boxes (`std.hot.try_box_new_shared_with_key`, `try_box_lease`, `box_restore`, and `box_retire`) instead of Rust heap pointers.
- `ns-blood-gen` scans Blood source files for the compiler-resolved `@java.extend` and `@java.override` marker traits defined in `ns-android-runtime` instead of using compiler proc-macros.
- Gradle targets `arm64-v8a` with `minSdk = 28` and `compileSdk = 35`.
- The codebase contains no C source files. The compiled `libhello_blood_activity.so` links only against `libc.so` and `libdl.so`.

## Limitations

- Without an explicit `BloodRuntime.release(proxy.__bloodHandle())` call, proxy cleanup runs when Java garbage collection enqueues the `PhantomReference` on the `BloodRuntime-Cleaner` thread.
- Generated API-level gates cover `android.api.Api29` through `android.api.Api36`. Members marked above API 36 clamp to `Api36`.
- The Gradle build targets `arm64-v8a` only.
