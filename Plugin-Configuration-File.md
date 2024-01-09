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
