Database Extensions allow for users to provide custom database solutions to the main plugin.

TicketManager should always load before your plugin. Please specify this in your plugin's configuration file.

# Registration
Registration is handled on Bukkit platforms via the ServicesManager class. This should be done during `onEnable()` like so:
```kotlin
override fun onEnable() {{
    val registry = Bukkit.getServicesManager()
        .getRegistration(TicketManagerDatabaseRegister::class.java)
        ?.provider
    // ...
}
```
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
Both functions accept a database name (its namespace in the registry) and a builder function used by TicketManager to construct the database object. It is advised that developers also put config reading in the builder to make it hot-reloadable.

```kotlin

```
# Implementation Details