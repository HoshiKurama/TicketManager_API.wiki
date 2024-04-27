TicketManager utilizes a flexible event system. While Java users cannot access the Kotlin-based system directly, the Java module contains an alternative entry point with just as much power. To access this system, use the global `TicketManagerJava` static object followed by its `EventBus` field. The event bus contains one method: `subscribe()`:

```Java
// Simple helper function here
Function<Creator, String> getNameOf = (creator) -> switch (creator) {
    case User user -> "Player (UUID = " + user.getUuid() + ")";
    case Console ignored -> "Console";
    default -> throw new IllegalStateException("Not possible in this context!");
};


// Subscribe to all TicketCreateEvent events
TicketManagerJava.EventBus.subscribe(TicketCreateEvent.class, (event) -> {
    var user = getNameOf.apply(event.getCreator());
    System.out.println(user + " created ticket #" + event.getId());
});

// Subscribe to all events which implement TicketEvent.SingleTicketAction
TicketManagerJava.EventBus.subscribe(TicketEvent.SingleTicketAction.class, (event) -> {
    var creator = getNameOf.apply(event.getCreator());
    var actor = getNameOf.apply(event.getAction().getUser());
    System.out.println(creator + " modified " + actor + "'s ticket!");
});

// Subscribe to all possible events
Runnable cancelListener = TicketManagerJava.EventBus.subscribe(TMEvent.class, (event) ->
        System.out.println("TM Event just fired!")
);

// Cancel listener
cancelListener.run();
```

The `subscribe()` method allows developers to listen for any event class or event interface that inherits from `TMEvent`. When listening to interfaces, all events which inherit from that interface will be forwarded to the listener. Additionally, all subscriptions return a handle to unsubscribe themselves. Simply invoke the Runnable to unsubscribe. The event bus allows new subscriptions to be created and destroyed at any time and on any thread. All events are documented in `com.github.hoshikurama.ticketmanager.api.events`.  

![Image of the hierarchy of events and interfaces](https://i.imgur.com/BApiPJc.png)

*Note: Technically there are two subscribe functions in the Java module. One is marked as deprecated and will be removed if TicketManager has an API 12.*