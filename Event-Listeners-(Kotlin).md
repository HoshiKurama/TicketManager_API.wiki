TicketManager contains a flexible event system built specifically for Kotlin developers. To access this system, use the global `TicketManager` object followed by the `EventBus` property. The event bus has a single function: `subscribe()`:

```kotlin
// Simple helper function for example
fun getNameOf(creator: Creator) = when (creator) {
    is Creator.User -> "Player (UUID = ${creator.uuid})"
    is Creator.Console -> "Console"
    else -> throw IllegalStateException("Not possible in this context!")
}


// Subscribe to all TicketCreateEvent events
TicketManager.EventBus.subscribe<TicketCreateEvent> {
    println("${getNameOf(it.creator)} created ticket #${it.id}")
}

// Subscribe to all events which implement TicketEvent.SingleTicketAction
TicketManager.EventBus.subscribe<TicketEvent.SingleTicketAction> {
    val creator = it.creator.run(::getNameOf)
    val actor = it.action.user.run(::getNameOf)
    println("$actor modified $creator's ticket!")
}

// Subscribe to all possible events
val cancelListener = TicketManager.EventBus.subscribe<TMEvent> {
    delay(10.seconds) // Suspendable!
    println("TM Event fired 10s ago")
}

// Cancel listener
cancelListener()
```

TicketManager's event bus allows developers to listen to both classes and interfaces so long as they inherit from `TMEvent`. When listening to interfaces, all events which inherit from that interface will be forwarded to the listener. Additionally, all subscriptions return a handle to unsubscribe themselves. Simply invoke the function to unsubscribe. The event bus allows new subscriptions to be created and destroyed at any time and on any thread. All events are documented in `com.github.hoshikurama.ticketmanager.api.events`.  

![Image of the hierarchy of events and interfaces](https://i.imgur.com/BApiPJc.png)

###### Important
Behind the scenes, the subscribe function is actually reified. However, because it is reified, kotlin developers are directly accessing the `EventBus` class, and its internals are exposed for inlining purposes. All bus internals are contained behind the `internal` property to eliminate accidental access of internals. _Please do not access the internal property unless you have a very good reason for doing so!_