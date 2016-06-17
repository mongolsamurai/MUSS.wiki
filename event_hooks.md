# Event Hooks

## Classes

All events are object instances of `muss.db.Event` or one of its subclasses.

All events that should produce some kind of in-game notification when they occur (i.e. those which are not behind-the-scene world manipulation) should be derived from `muss.db.VisibleEvent` or a subclass thereof.

Several sample subclasses that illustrate the intended use for a subclass are defined in `muss.scripts`, along with some sample event objects.

### Subclasses

Generally, an Event subclass should be defined to capture a specific type of behavior that should occur when an event of this class is triggered. This logic should be presented in the method `<subclass>.trigger(self, source, player, **kwargs)`. `source` represents the object to which the event is registered at the time it is triggered, while `player` represents the player object which caused the trigger to be tripped. _(the player parameter is likely to be renamed when event hooks are implemented in places other than world commands.)_

Objects of subclasses of `VisibleEvent` should be instantiated with at least one of `emit=<str>` or `send=<str>` provided as a parameter to the constructor. Any argument provided for `send` will be sent to the triggering player when the event occurs. An argument provided for `emit` will be displayed to everyone at the location of `source` (except when both `emit` and `send` are provided, in which case the triggering player will see only `send` and not both.)

Strings provided to `emit` will be formatted as they are triggered. `{obj}` will be replaced with the name of the `source` object, and (for `emit` only,) `{player}` will be replaced with the name of the triggering player.
Further parametrization can be done in the `trigger()` method of the subclass. Certain hooks will specify additional case-specific parameters. These can be discovered using the debug event object, `db.scripts.debug` _(not yet implemented.)_

## Game Interface

A game interface has yet to be developed to interact with the events system. For now, all event creation and registration must be done through the repl.

### Potential Mechanics

One proposed model for interacting with events and event registration involves a new class hierarchy derived directly from `db.Object`, and would function as follows:

_Note: this is proposed functionality only. at this time, none of this has been implemented._

_Note: I use a fantasy magic theme for the following description, but this theme shouldn't actually be intrinsic to the system, for reasons that are probably obvious. it is used here simply for illustrative purposes._

1. Spellbooks (_db.EventLibrary(Object)_)
  * A spellbook object is an in-game representation of a Python library of Event objects. It deals with objects only, not with class definitions.
  * The purpose of the spellbook class is essentially to bind python `Event` objects into the namespace of the game engine, to allow other command to work with them with greater syntactic simplicity, and without requiring that the user have a deep understanding of the game engine or of python programming.
  * A spellbook can be created using the `create` command, with the form `create muss.db.EventLibrary <python module> <name>`
  * A created spellbook contains an immutable list of spells once created, with each spell corresponding to one object declared in the specified module.
  * Defining `Event` subclasses and declaring `Event` object instances is beyond the scope of this command system. The user is expected to do this by writing python.

2. Scrolls (_db.EventApplicator(Object)_)
  * A scroll object is an in-game tool used to apply an event to an object.
  * The purpose of the scroll class is to provide an in-game interface to the `register_event()` method of in-game objects.
  * A scroll can be created using a new command: `scribe <spellbook_name>.<spell_name>`, where `<spell_name>` is the `name` attribute of an `Event` object bound in the named spellbook, which must be available to the player. _The command name should probably be changed to be something more generic, or be given some aliases._
  * Successfully scribing a scroll creates a new object in the player's inventory named e.g. "scroll of <spell_name>". _The class object descriptor prefix ("scroll of ") should be customizable by some mechanism to avoid forcing a fantasy magic theme on the whole event system._
  * Scrolls are expended to apply the registered event object onto a chosen object, with a new command: `use <scroll_name> <target_object>.<trigger>` _(or some variant thereof... perhaps `read` as an alternate syntax for fantasy themed games.)_
  * On use, the scroll object calls `<target_object>.register_event(<trigger>, <event>)`, where `<trigger>` is the trigger string that will cause the event to occur, and `<event>` is the event object bound to the "spell name" from which the scroll was created. It then (optionally?) calls `self.destroy()`.

3. Wands (_db.EventInvoker(Object)_)
  * A wand object functions is an in-game object which has an event registered to it using a custom trigger (`'zap'` is a likely candidate).
  * The purpose of a wand is to provide an interface to an alternate method of invoking `db.Object.run_event()`.
  * Wands are created in a similar method to scrolls, probably a command resembling `enchant <spellbook>.<spell_name>`, which would yield a `wand of <spell_name>`.
  * When an event registered to the wand is triggered in the required way (by means of a new command, perhaps `zap <wand_name> <target>`), the event is called using the target as the triggering entity: `<wand>.run_event('zap', <target>, wielder=<carrying_player>)`.
  * By this mechanism, an event can "be triggered" by an entity which is otherwise not inclined to take an action that could be predicted or recognized by a pre-placed event registration (such as an inanimate object, or unpredictable other player), at the whim of a "third party" (the wand holder).
  * Without this feature, all events occur as a result of interaction between a source (the object to which the event is registered) and the triggering entity. With a wand, an event can be triggered by an event between the source and an acting entity, but the effects can occur between the source and a different entity. Among other things, this could be used to greatly speed up world creation. It also provides a point from which to build richer sorts of player interaction (e.g. combat systems, active NPCs).