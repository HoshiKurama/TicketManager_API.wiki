Database Extensions allow for users to provide custom database solutions to the main plugin. TicketManager should always load before your plugin. Please specify this in your plugin's configuration file.

TODO: TALK ABOUT HOW TM IS VERY MULTITHREADED AND CONCURRENT

# Registration
Registration is handled on Bukkit platforms via the ServicesManager class. This should be done during `onEnable()`.
```kotlin
override fun onEnable() {{
    val registry = Bukkit.getServicesManager()
        .getRegistration(TicketManagerDatabaseRegister::class.java)
        ?.provider
    // ...
}
```
⠀  
Once acquired, users have 3 functions which can register their extension. Kotlin users only need to know about the first 2. Don't worry about the function inputs and outputs for now. These will be explained soon.
```kotlin
// Option 1: Kotlin users with Coroutines
fun register1(
    databaseName: String,
    builder: () -> AsyncDatabase
): () -> Unit

// Option 2: Kotlin users with CompleteableFuture
fun register2(
    databaseName: String,
    builder: () -> CompletableFutureAsyncDatabase
): () -> Unit
```
⠀  
Both functions accept a database name (users paste this verbatim in the TM config file) and a builder function used by TicketManager to construct the database object. All values are overridable, including CACHED_H2 shipped with the plugin. It is advised that developers also put config reading in the builder to make it hot-reloadable for end-users. For example:
```kotlin
val handler = registry?.register1("MyDatabase") { MyDatabase() }
```
⠀  
Make sure to store this handler somewhere safe! It'll be used in the `onDisable()` function later.


# Implementation Details
TicketManager currently has two database interfaces:
- `AsyncDatabase`: used by `register1()` and relies on Kotlin's Coroutines. Hence, most functions are suspending and return the expected type.
- `CompletableFutureAsyncDatabase`: used by `register2()` and relies on Java's CompletableFutures. Hence, all functions are non-suspending and return the type wrapped in a CompletableFuture.

Internally, `CompletableFutureAsyncDatabase` instances are wrapped with an adapter which converts it to an `AsyncDatabase`.


```kotlin

```