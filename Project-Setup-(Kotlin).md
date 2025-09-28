Before hooking into TicketManager, you'll need to prepare your existing project environment. This guide is primarily written for people outlined below, but others are welcome to follow along and convert steps as needed.


Target Audience:
- You are a Kotlin developer, and
- You are using the Kotlin DSL for Gradle.

# Step 1: Import TicketManager
The TicketManager API (TM:API) uses JitPack to handle distribution.

```kotlin
repositories {  
    maven("https://jitpack.io")  
}  
  
dependencies { 
    // Common Module: contains all data types as well as the actual hooks used by TicketManager.
    // This is required regardless of platform or language used.
    compileOnly("com.github.HoshiKurama.TicketManager_API:Common:${releaseVersion}")

    // Java Module: contains various interfaces, classes, and adapters to make development
    // in Java easier/possible. Only Kotlin developers should remove this.
    compileOnly("com.github.HoshiKurama.TicketManager_API:Java:${releaseVersion}")

    // TMCoroutine Module: Contains some coroutine-based tools utilized within TM:SE. NOT
    // recommended unless you specifically want to launch independent coroutines utilizing
    // TicketManager's CoroutineDispatcher. 
    compileOnly("com.github.HoshiKurama.TicketManager_API:TMCoroutine:${releaseVersion}")  
}
```

# Step 2: exclude Kotlin(x) dependencies
TM:SE relies on specific Kotlin(x) libraries that are shaded into TM:Core _(Fabric version relies on the Fabric Language Kotlin Mod)_. This is not an issue if you don't plan on shading or relocating dependencies using a tool like ShadowJar. If you plan to shade dependencies, developers should **not** include the following dependencies in the final jar to prevent classloader issues:
- `kotlin-reflect`
- `kotlinx-coroutines-core-jvm`
- `kotlinx-coroutines-core`
- `kotlinx-datetime-jvm`
- `kotlinx-serialization-json-jvm`
- `kotlin-stdlib-jdk8`

Specific versions are available in the latest `build.gradle.kts` for any particular SE platform.

# Extra Step
This part is unnecessary and kept here more for legacy purposes and as a helpful reference. If you need ShadowJar for relocating but don't want anything shaded, you can use this:
```kotlin
tasks.shadowJar {
    dependencies {
        include(dependency("ignore:ignore:*"))
    }
}
```