Event-Driven Programming in Node.js - Logical pattern where you can choose to confine programming to avoid issues of complexity/collision.

Example: events happen on web browsers - clicking triggers an event. These actions typically trigger functions

EventEmitter - can create events that call functions. 
Can remove listeners if needed through removeListener (must pass in an intended event to remove) or removeAllListeners methods.

Object-Oriented Programming - all behavior of an individual unit/object handled from code within that unit. Applications with this idea are built with many units that all speak/interact with one another.

Event-Driven Programming - can actually reverse the flow of communication between our objects