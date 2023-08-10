Database Extensions allow for users to provide custom database solutions to the main plugin.

TicketManager should always load before your plugin. Please specify this in your plugin's configuration file.

# Registration
Registration is handled on Bukkit platforms via the ServicesManager class. This should be done during `onEnable()`.
```kotlin
override fun onEnable() {{
    val tmDbRegister = Bukkit.getServicesManager()
        .getRegistration(TicketManagerDatabaseRegister::class.java)
        ?.provider
    // ...
}
```
Once acquired, users have three ways to register their database implementation.

# Implementation Details