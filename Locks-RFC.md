## Functionality ##
* Every object has an **owner**, a Player.
 * All players own themselves. (Even kinky ones.)
 * Non-player objects are initially owned by the player who created them.
* An object's owner sets **locks** on the object, to control how others may interact with it.
 * Different locks control access to different functionality; a player might pass an object's *use* lock, but fail its *pick-up* lock, as would be appropriate for a bolted-down machine.
 * By default, the owner is allowed to do anything to the object; other than that I'm not sure. Probably default-permissive for some actions and default-restrictive for others.
* **Attributes** are owned and locked distinctly from the objects where they are defined.
 * The owner of an object is not necessarily the owner of all that object's attributes, and does not necessarily have full access to all of them.

## Implementation ##
* Every object has lock methods, such as `lock_use`, that take a player and return `True` (permitting the behavior) or `False` (prohibiting it).
* In-game commands (syntax tbd) provide a sensible UI to set these lock methods in the most common cases, like "allow me and Fred but no one else"
* Any code that needs to do anything to an Object must use a context manager to declare whose authority is involved. ("do anything" means anything with a lock on it, including reading or writing attributes)
 * Like this:
```python
    with muss.security.authority_of(player):
        del player.important_data
```
* If that authority fails the lock, the built-in code (all methods exposed to user-written code, including `__getattribute__`) raises `LockError`. Built-in commands will, and user-written commands should, handle `LockError` by printing a useful and specific error message.
* If no authority is provided, a different exception is raised. This isn't "the user isn't allowed to do that to that object," it's "the code is incorrect."
* System code can run under `authority_of(SYSTEM)`, which automatically passes all locks without checking.
 * Players with admin privileges might have a command to invoke this, in a *sudo* sort of way.
* Locks themselves can't be locked; `__getattribute__` doesn't bother checking, in order to avoid recursing infinitely. (Probably; this depends on the implementation details of where the locks actually go.)

## Open Questions ##
* How can attribute locks be implemented sanely?
 * One answer is to wrap all attributes in an object that holds onto their content and lock functions, but I (rzl) would much prefer if in-game attributes were identical to Python attributes.
 * Another answer is to store the locks on the object; for every attribute `foo`, have methods `lock_get_foo`, `lock_set_foo`, and another attribute tracking `foo`'s owner. This is cumbersome, and smells terrible.
 * A third answer is to store the locks on some sort of `LockManager` the object carries around, but that strikes me as even more cumbersome.
 * Maybe the object has a dict mapping attr names to `AttrLock` objects, each of which has get and set lock methods?
* What is the default authority for user-defined code?
 * If Alex runs a command defined on Sam's instance of Pat's class, whose authority can that command acquire?