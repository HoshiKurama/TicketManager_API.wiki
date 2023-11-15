**NOTE: THIS PAGE IS A WIP**
***

Extensions are the most powerful form of TicketManager flexibility, allowing developers to augment or replace plugin behaviour. Through these, it is possible to add new features.


# Plugin Configuration File
Depending on your platform, your plugin configuration file will need some additions:
<table>
<tr><th> Platform </th><th> File Name </th><th> Addition </th></tr>
<tr><td> Spigot </td><td> `plugin.yml` </td>
<td>

```yml
depend: [TicketManagerCore]  
loadbefore: [TicketManager]
```

</td></tr>
<tr><td> Paper </td><td> `paper-plugin.yml` </td><td>  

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
<tr><td> Fabric </td><td> `fabric.mod.json` </td><td> TODO! Still working on this</td></tr>
</table>


# Registration


# Extension Types
Not all extensions are the same. Some outright replace TicketManager functionality 







However, with great power comes great responsibility. Many of these _define_ how TicketManager operates and thus lack any form of exception handling.



Database Extensions allow for users to provide custom database solutions to the main plugin. TicketManager should always load before your plugin. Please specify this in your plugin's configuration file.