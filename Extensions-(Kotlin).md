Extensions are the most powerful form of TicketManager flexibility, allowing developers to augment or replace plugin behaviour. Through these, it is possible to add new features.

_Important Note: The types listed on this page are used natively by both TicketManager and Kotlin developers. Java developers should use the TM:API Java module, which have the same names but with Java appended to the end._

# Plugin Configuration File
Depending on your platform, your plugin/mod configuration file will need some additions:
<table>
<tr><th> Platform </th><th> File Name </th><th> Addition </th></tr>
<tr><td> Spigot </td><td> <code>plugin.yml</code> </td>
<td>

```yml
depend: [TicketManagerCore]  
loadbefore: [TicketManager]
```

</td></tr>
<tr>
  <td> Paper </td><td> <code>paper-plugin.yml</code> </td><td>  

```yml
dependencies:  
  server:  
    TicketManager:  
      required: true  
      load: AFTER  
      join-classpath: false  
    TicketManagerCore:  
      required: true  
      load: BEFORE  
      join-classpath: true
```

</td></tr>
<tr><td> Fabric </td><td> <code>fabric.mod.json</code> </td><td>

```json
{
  "depends": {
    "ticketmanager": ">=<VERSION HERE>"
  }
}
```

</td></tr>
</table>


# Extension Types
Not all extensions are the same. Some only augment how TicketManager runs while others outright replace functionality. Knowing the difference is crucial to building a functioning extension. For more information on each specific type, refer to the source documentation.

One commonality between all extensions is that Extension types act like factories. They are only registered once, but the function inside will be called any time the application is starting or reloading.

### Extensions which Replace:
<table>
  <tr>
    <td><code>ConfigExtension</code></td>
    <td><code>DatabaseExtension</code></td>
    <td><code>LocaleExtension</code></td>
    <td><code>PermissionExtension</code></td>
  </tr>
</table>
These types are the most powerful because they replace any functionality with their own. Because they provide implementation details essential for TicketManager to operate, any uncaught exceptions here will make the application fail startup. Additionally the registry will only accept one successful registration per listed type. TicketManager will only register its default implementation if the associated registry is still empty during initialization.

### Extensions which Augment:
<table>
  <tr>
    <td><code>PlayerJoinExtension</code></td>
    <td><code>PreCommandExtension</code></td>
    <td><code>RepeatingTasksExtension</code></td>
  </tr>
</table>
While less powerful than the types above, they are still extremely useful. These allow developers to modify or perform extra operations based on existing behaviour. Unlike the replacing types, these allow multiple registrations for multiple different behaviours. Additionally, as they are not essential for TicketManager to function, they will automatically catch any exceptions thrown and print the stacktrace.

# Registration
TicketManager uses a common registry system for all platforms. Once TicketManager (SE) is instructed to begin initialization, the registries might technically still accept requests, but this will not alter the application. Make sure to register your extensions at the correct time based on your platform:
- **Spigot/Paper:** any time between TM:Core `onEnable()` and TM:SE `onEnable()`.
- **Fabric:** within the `onInitializeServer()` function.

To access any registry, call the global `TicketManager` object, then select the applicable registry and call one of two registration functions *(non-Kotlin users should use an adapter module)*:
```kotlin
// Registration by KClass. Note: The primary constructor must be 
// empty, or else the request will be rejected.
TicketManager.ExampleRegistry.register(ExampleExtension::class)

// Passing in an instance of the class also works! This allows for
// developers to build Extensions using complex state if needed
val exampleExtension = ExampleExtension(/* some data here */)
TicketManager.ExampleRegistry.register(exampleExtension) 
```
These functions also return a `RegistrationResult` either of type `RegistrationResult.Accepted` or `RegistrationResult.Rejected`. If rejected, the instance will also contain a reason.
