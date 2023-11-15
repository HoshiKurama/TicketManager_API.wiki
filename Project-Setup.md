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

# Step 2: relocate Kotlin(x) dependencies







The Paper/Spigot platform versions rely on specific Kotlin(x) libraries that are shaded and relocated into TM:Core. To prevent classloader problems, do not include the following dependencies in your final JAR:
- `kotlin-reflect`
- `kotlinx-coroutines-core-jvm`
- `kotlinx-coroutines-core`
- `kotlinx-datetime-jvm`
- `kotlinx-serialization-json-jvm`


Please refer to the versions specified in the `build.gradle.kts` for your particular platform.


# Relocating Kotlin(x) Dependencies
Kotlin developers must take extra steps to ensure that their plugin plays nicely with TicketManager. The plugin includes these libraries:
- kotlin-reflect
- kotlinx-coroutines-core-jvm
- kotlinx-coroutines-core
- kotlinx-datetime-jvm
- kotlinx-serialization-json-jvm

To ensure your plugin operates smoothly with TicketManager, the libraries above should not be included in the final jar and instead be relocated to TicketManager's version. Developers can use the ShadowGradle plugin if on Gradle. Their team also has documentation on how to set the plugin up.

| Original Location | Relocated Location |
|--|--|
| kotlin | com.github.hoshikurama.ticketmanager.shaded.kotlin |
| kotlinx | com.github.hoshikurama.ticketmanager.shaded.kotlinx |


If planing to ship a JAR with dependencies included, make sure the listed libraries are excluded. Users don't need to worry about this step if they aren't using ShadowGradle to include dependencies in the final JAR.