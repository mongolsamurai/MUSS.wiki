    class Object(object):
        move(self, player=None, destination)
            auth = muss.locks.authority()
            if destination == self.location:
                raise UserError("wat")
            self.location.locks["remove"](auth) or raise LockFailedError
            destination.locks["insert"](auth) or raise LockFailedError
            use_system_auth = False
            if player:
                if destination == player:
                    locks["take"](auth) or raise LockFailedError
                    use_system_auth = True
                elif self.location == player:
                    locks["drop"](auth) or raise LockFailedError
                    use_system_auth = True
             if use_system_auth:
                # we passed take/drop, we don't need to pass the attribute lock
                with authority_of(muss.locks.SYSTEM):
                    self.location = destination
             else:
                # this is something other than a player taking/dropping, check the attribute lock against our auth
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