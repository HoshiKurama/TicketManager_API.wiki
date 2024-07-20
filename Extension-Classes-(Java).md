Extensions are the most powerful form of TicketManager flexibility, allowing developers to augment or replace plugin behaviour. Through these, it is possible to add new features.

*Important Note: This page is for Java and non-Kotlin developers. The native API entry points are generally unusable outside Kotlin. The TM:API Java module provides Java-friendly registration points and registration-related types. These internally get adapted and passed on to a native registration point.*

# Extension Types
Not all extensions are the same. Some only augment how TicketManager runs while others outright replace functionality. Knowing the difference is crucial to building a functioning extension. For more information on each specific type, refer to the source documentation.

One commonality between all extensions is that Extension types act like factories. They are only registered once, but the function inside will be called any time the application is starting or reloading.

### Extensions which Replace:
<table>
  <tr>
    <td><code>ConfigExtensionJava</code></td>
    <td><code>DatabaseExtensionJava</code></td>
    <td><code>LocaleExtensionJava</code></td>
    <td><code>PermissionExtensionJava</code></td>
  </tr>
</table>
These types are the most powerful because they replace any functionality with their own. Because they provide implementation details essential for TicketManager to operate, any uncaught exceptions here will make the application fail startup. Additionally the registry will only accept one successful registration per listed type. TicketManager will only register its default implementation if the associated registry is still empty during initialization.

### Extensions which Augment:
<table>
  <tr>
    <td><code>PlayerJoinExtensionJava</code></td>
    <td><code>PreCommandExtensionJava</code></td>
    <td><code>RepeatingTasksExtensionJava</code></td>
  </tr>
</table>
While less powerful than the types above, they are still extremely useful. These allow developers to modify or perform extra operations based on existing behaviour. Unlike the replacing types, these allow multiple registrations for multiple different behaviours. Additionally, as they are not essential for TicketManager to function, they will automatically catch any exceptions thrown and print the stacktrace.

# Registration
TicketManager uses a common registry system for all platforms. Once TicketManager (SE) is instructed to begin initialization, the registries might technically still accept requests, but this will not alter the application. Make sure to register your extensions at the correct time based on your platform:
- **Spigot/Paper:** any time between TM:Core `onEnable()` and TM:SE `onEnable()`.
- **Fabric:** within the `onInitializeServer()` function.

To register an extension, select the applicable static registry field from the `TicketManagerJava` class, then call one of two registration functions:
```java
// Registration by Class. Note: The primary constructor must be 
// empty, or else the request will be rejected.
TicketManagerJava.ExampleRegistry.register(ExampleExtension.class)

// Passing in an instance of the class also works! This allows for
// developers to build Extensions using complex state if needed
var exampleExtension = new ExampleExtension(/* some data here */)
TicketManagerJava.ExampleRegistry.register(exampleExtension) 
```
These functions also return a `RegistrationResult` either of type `RegistrationResult.Accepted` or `RegistrationResult.Rejected`. If rejected, the instance will also contain a reason.
