# Event Hooks

## Classes

All events are object instances of `muss.db.Event` or one of its subclasses.

All events that should produce some kind of in-game notification when they occur (i.e. those which are not behind-the-scene world manipulation) should be derived from `muss.db.VisibleEvent` or a subclass thereof.

Several sample subclasses that illustrate the intended use for a subclass are defined in `muss.scripts`, along with some sample event objects.

Generally, an Event subclass should be defined to capture a specific type of behavior that should occur when an event of this class is triggered. This logic should be presented in the method `<subclass>.trigger(self, source, player, **kwargs)`. `source` represents the object to which the event is registered at the time it is triggered, while `player` represents the player object which caused the trigger to be tripped. _(the player parameter is likely to be renamed when event hooks are implemented in places other than world commands.)_

Objects of subclasses of `VisibleEvent` should be instantiated with at least one of `emit=<str>` or `send=<str>` provided as a parameter to the constructor. Any argument provided for `send` will be sent to the triggering player when the event occurs. An argument provided for `emit` will be displayed to everyone at the location of `source` (except when both `emit` and `send` are provided, in which case the triggering player will see only `send` and not both.)

Strings provided to `emit` will be formatted as they are triggered. `{obj}` will be replaced with the name of the `source` object, and (for `emit` only,) `{player}` will be replaced with the name of the triggering player.
Further parametrization can be done in the `trigger()` method of the subclass. Certain hooks will specify additional case-specific parameters. These can be discovered using the debug event object, `db.scripts.debug` _(not yet implemented.)_