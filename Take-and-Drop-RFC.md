    class Object(object):
        move(self, player=None, destination)
            if destination == self.location:
                raise UserError("wat")
            self.location.locks["remove"]() or raise LockFailedError
            destination.locks["insert"]() or raise LockFailedError
            player = muss.locks.authority()
            if destination == player:
                locks["take"]() or raise LockFailedError
            elif self.location == player:
                locks["drop"]() or raise LockFailedError
             else:
                # this is something other than a player taking/dropping, so check the attribute lock
                self.location = destination
            # we passed take/drop, we don't need to pass the attribute lock
            with authority_of(muss.locks.SYSTEM):
                self.location = destination

    class Take(Command):
        execute(self, player, args):
            with authority_of(player):
                args["thing"].move(player, player)
            player.emit("something informative")

    class Drop(Command):
        execute(self, player, args):
            with authority_of(player):
                args["thing"].move(player, player.location)
            player.emit("something informative")