# Event Hooks

## Classes

All events are object instances of `muss.db.Event` or one of its subclasses.

All events that should produce some kind of in-game notification when they occur (i.e. those which are not behind-the-scene world manipulation) should be derived from `muss.db.VisibleEvent` or a subclass thereof.

Several sample subclasses that illustrate the intended use for a subclass are defined in `muss.scripts`, along with some sample event objects.

### Subclasses

Generally, an Event subclass should be defined to capture a specific type of behavior that should occur when an event of this class is triggered. This logic should be presented in the method `<subclass>.trigger(self, event_source, trigger_source, **kwargs)`. `event_source` represents the object to which the event is registered at the time it is triggered, while `trigger_source` represents the player or other object which caused the trigger to be tripped.

Objects of subclasses of `VisibleEvent` should be instantiated with at least one of `emit=<str>` or `send=<str>` provided as a parameter to the constructor. Any argument provided for `send` will be sent to the triggering player when the event occurs. An argument provided for `emit` will be displayed to everyone at the location of `source` (except when both `emit` and `send` are provided, in which case the triggering player will see only `send` and not both.)

Strings provided to `emit` will be formatted as they are triggered. `{obj}` will be replaced with the name of the `event_source` object, and (for `emit` only,) `{trigger_source}` will be replaced with the name of the triggering player.
Further parametrization can be done in the `trigger()` method of the subclass. Certain hooks will specify additional case-specific parameters. These can be discovered using the debug event object, `db.scripts.debug` _(not yet implemented.)_

## Applying Events To The World

The method for enabling an event to trigger in the game world is by using an object's `Object.register_event()` method. This applies the event to the object with a specified trigger word. When something happens to that object, the object's `Object.run_events()` method is invoked with a keyword corresponding to what happened. If the keyword matches the trigger word of any registered events, those events are triggered and go off.

All objects support this method. When a player uses a command, hooks trigger on the player and on any objects that the command interacts with with one (or some times more) keyword(s) corresponding to the action. There is a list of these keywords provided below, under Hooked Events.

### Game Interface

A game interface has yet to be developed to interact with the events system. For now, all event creation and registration must be done through the repl.

Development is this is under way (see [Event Tools](Event Tools)).

## Hooked Events
`equip`, `wear`, and `don` are all run on the calling player, and on the gear they wish to equip, when trying to wear something.

`wearing`, `equipped`, and `gear` are all run on the calling player when they call equip with no arguments to see what they're wearing.

`unequip`, `remove`, and `doff` are run on the calling player and the gear they wish to remove, when they use one of those three commands.

`give` and `put` are both run on the calling player and on the item they are attempting to get rid of, when they call a corresponding command.`drop` is called on t

`accept` and `receive` are both run on the receiving player or object when someone tries to give something to them or it.

`drop` is run on a player wishing to drop an object, as well as on the object they are dropping.

`go` is run on a traveling player and on the exit they wish to use whenever they attempt to move between rooms with the go command.

`inventory` is run on the calling player when they try to check their inventory.

`look` is run on a calling player and on the thing they wish to look at (this includes their current location in the case of no argument given to the look command)

`take` and `get` are run on a calling player and on the item they wish to take.

`steal` and `loot` are run on an object's location when a player tries to take or get an item from a place that is not their location (e.g. a chest, another player, etc.)