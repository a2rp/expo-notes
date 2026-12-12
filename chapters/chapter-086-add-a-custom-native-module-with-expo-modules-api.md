# Chapter 086 - Add a Custom Native Module with the Expo Modules API

Most app features can use JavaScript or an existing package. A custom native module is useful when the app needs a platform API that is not exposed by the current libraries. Native modules bridge a small, well-defined API from Kotlin/Swift (or another native implementation) to JavaScript.

## 1. Decide whether a custom module is needed

Before writing native code, check whether a maintained package already supports the feature and the project's SDK. A custom module adds platform code, build configuration, testing, and maintenance. Use it when the native capability is necessary and no suitable implementation exists.

## 2. Define a narrow JavaScript contract

Keep the public API small and typed:

```tsx
import { requireNativeModule } from 'expo-modules-core';

type DeviceToolsModule = {
  getDeviceLabel(): string;
  add(left: number, right: number): number;
};

export default requireNativeModule<DeviceToolsModule>('DeviceTools');
```

The module name must match the native implementation. A narrow contract is easier to test and less likely to expose platform details unnecessarily.

## 3. Create a local Expo module

The Expo Modules API provides a structure and definition system for modules. A typical module declares its name and functions in a module definition, then implements platform behavior in Kotlin and Swift as needed. Exact templates and APIs can change with tooling versions; generate or follow the template compatible with the project's Expo SDK.

Illustrative Kotlin shape:

```kotlin
class DeviceToolsModule : Module() {
  override fun definition() = ModuleDefinition {
    Name("DeviceTools")
    Function("add") { left: Int, right: Int -> left + right }
  }
}
```

Illustrative Swift shape:

```swift
public class DeviceToolsModule: Module {
  public func definition() -> ModuleDefinition {
    Name("DeviceTools")
    Function("add") { (left: Int, right: Int) in left + right }
  }
}
```

These snippets show the idea, not a complete package scaffold. Use the generated template for module metadata, autolinking, and platform setup.

## 4. Handle async native work

Long-running or device operations should be exposed as asynchronous functions. Return a promise or event when results arrive. Keep work off the UI thread where the platform requires it, and translate native errors into safe, useful JavaScript errors.

```tsx
type ScannerModule = {
  scan(): Promise<{ value: string }>;
};
```

Validate input at the boundary. JavaScript types alone do not guarantee runtime data is valid when calls cross the native bridge.

## 5. Handle platform differences

If a module supports both iOS and Android, implement and test both. If a capability exists on only one platform, return a clear unsupported result or provide a JavaScript fallback. Do not silently return fabricated values.

## 6. Build and test native code

Adding a native module changes the native binary. Create a development build, run it on real platform targets, test error cases, and verify module registration. Fast refresh cannot install new native code into an existing binary.

## 7. Security and maintenance

- Expose only the native methods the app requires.
- Check permissions and authorization inside the native workflow where needed.
- Do not return sensitive device identifiers without a clear use and permission basis.
- Document supported platforms and module behavior.
- Pin compatible dependencies and retest after SDK upgrades.

## Exercises with answers

### Exercise 1

**Question:** When should you create a custom native module?

**Answer:** When a required native capability is not already available through a suitable compatible package or JavaScript API.

### Exercise 2

**Question:** Why keep the JS contract narrow?

**Answer:** It limits coupling, makes behavior easier to test, and avoids exposing platform implementation details.

### Exercise 3

**Question:** Does adding a native module require a new app build?

**Answer:** Yes. The native module must be compiled into a development or release binary.

### Exercise 4

**Question:** What should an Android-only module do on iOS?

**Answer:** Return a clear unsupported result or use a deliberate fallback; do not pretend the operation succeeded.

## Coding challenge: define a safe native API wrapper

**Task:** Wrap a native `add` function so invalid inputs are rejected before crossing the native boundary.

**Solved answer:**

```tsx
const NativeTools = requireNativeModule<{ add(a: number, b: number): number }>('DeviceTools');

export function addSafely(a: number, b: number): number {
  if (!Number.isFinite(a) || !Number.isFinite(b)) {
    throw new TypeError('Both values must be finite numbers.');
  }
  return NativeTools.add(a, b);
}

addSafely(2, 3); // 5, assuming the native module is installed.
```

Also test missing-module behavior, platform support, and native exceptions in a development build.

## Key takeaways

- Prefer an existing compatible package before building native code.
- Define a small typed interface and implement each target platform deliberately.
- Native modules require a new development/release build and real-device testing.
- Validate boundary inputs and document unsupported platform behavior.

## References

- [Expo Modules API](https://docs.expo.dev/modules/overview/)
