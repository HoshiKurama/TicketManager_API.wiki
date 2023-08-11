TicketManager allows developers to listen for certain events.

# Currently Supported Events
Below is a list of all event classes. The gist of each is included for convenience, and the API Javadocs contain more information, such as the data each event contains.

| Event Class | Cancellable | Fire Condition |
|--|--|--|
| `AsyncTicketModifyEvent` | False | Any successful ticket modification or creation request; generally does not wait for database writing |

# Implementation
Events operate as usual on each platform. Developers not familiar with their target platform's event system should refer to relevant documentation. The primary information of note is that TicketManager events are fired asynchronously.