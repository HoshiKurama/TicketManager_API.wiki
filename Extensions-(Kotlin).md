**NOTE: THIS PAGE IS A WIP**
***

Extensions are the most powerful form of TicketManager flexibility, allowing developers to augment or replace plugin behaviour. Through these, it is possible to add new features.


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
Not all extensions are the same. Some only augment how TicketManager runs while others outright replace functionality. Knowing the difference is crucial to building a functioning extension.

_Important Note: The registry and extension types listed here are used natively by both TicketManager and Kotlin developers. Java developers should use the TM:API Java module, which have the same names but with Java appended to the end._

### Extensions which Replace:
<table>
  <tr>
    <td><code>ConfigExtension</code></td>
    <td><code>DatabaseExtension</code></td>
    <td><code>LocaleExtension</code></td>
    <td><code>PermissionExtension</code></td>
  </tr>
</table>

These types are the most powerful because they replace any functionality with their own. TicketManager cannot operate without any of them, so any uncaught exceptions will make the application fail startup. Additionally the registry will only accept one successful registration per listed type. TicketManager will only register its default implementation if the associated registry is still empty during initialization.
