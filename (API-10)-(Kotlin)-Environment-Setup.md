Anyone wishing to utilize TicketManager first needs to set up their IDE project. A few things of note before continuing:

This guide assumes the following:
- You are a Kotlin developer
- You already know how to set up a Minecraft plugin project
- You are using the Kotlin DSL for Gradle.

Java developers should consult the Java-specific guide (other JVM-based languages, y'all are on your own). Additionally, all build system examples are shown with the Kotlin DSL for Gradle. If you use something else, you'll need to find equivalent actions, but each step provides general instructions for you.

# Repository Information
The TicketManager API uses JitPack to distribute its dependencies under the group ID `com.github.HoshiKurama.TicketManager_API`. The table below outlines all current artifacts and their uses:

| Artifact ID | Description |
|--|--|
| Common | Contains all data which is common throughout any TicketManager add-on. Every plugin will always need this. |
| Paper | Despite the name, this contains hooks into TicketManager for Bukkit-based platforms. |

As an example, a developer creating an add-on for SE 10.0.0 must add the following to their `build.gradle.kts`:
```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    implementation("com.github.HoshiKurama.TicketManager_API:Paper:10.0.0")  
    implementation("com.github.HoshiKurama.TicketManager_API:Common:10.0.0")
}
```
# Relocating Kotlin(x) Dependencies
Kotlin developers must take extra steps to ensure that their plugin plays nicely with TicketManager. The plugin includes these libraries:
- kotlin-reflect
- kotlin-stdlib-jdk8
- kotlinx-collections-immutable
- kotlinx-coroutines-core-jvm
- kotlinx-coroutines-core
- kotlinx-datetime-jvm
- kotlinx-serialization-json-jvm'

To ensure your plugin operates smoothly with TicketManager, the libraries above should not be included in the final jar and instead be relocated to TicketManager's version. Developers can use the ShadowGradle plugin if on Gradle. Their team also has documentation on how to set the plugin up.

| Original Location | Relocated Location |
|--|--|
| kotlin | com.github.hoshikurama.ticketmanager.shaded.kotlin |
| kotlinx | com.github.hoshikurama.ticketmanager.shaded.kotlinx |

If only relying on the kotlin(x) libraries above, it's possible to perform a blanket relocation:
```kotlin
tasks {
    shadowJar {
        relocate("kotlin", "com.github.hoshikurama.ticketmanager.shaded.kotlin")  
        relocate("kotlinx", "com.github.hoshikurama.ticketmanager.shaded.kotlinx")
    }
}
```
However, if your plugin includes any kotlin(x) libraries other than those listed, you will need to relocate the listed ones to TicketManager's shaded location. Your own libraries can go wherever you please.

If planing to ship a JAR with dependencies included, make sure the listed libraries are excluded. Users don't need to worry about this step if they aren't using ShadowGradle to include dependencies in the final JAR.