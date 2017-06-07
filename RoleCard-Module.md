# RoleCard Module

Aside from the first role command, all others **require the Narrator role**.

## role (string role)

Displays the role card for string role.

## role addv (string name)

Adds a Villager role.

## role addv (string name, double rate)

Adds a Villager role, with a given spawn rate.

## role addww (string name)

Adds a Werewolf role.

## role addww (string name, double rate)

Adds a Werewolf role, with a given spawn rate.

## role remove (string name)

Removes a role with the given name.

### Aliases 

* `role delete (string name)`
* `role - (string name)`

## role set rate (string name, double rate)

Sets the spawn rate of the role with `string name` to `double rate`

## role null rate (string name)

Sets the spawn rate of the role with `string name` to null. This role will not be automatically assigned by `role assign`.

## role assign

Assigns roles to players with `IRole player` randomly.

## role reset

Resets roles assigned by `role assign`.

## role show

Shows the results of `role assign`.

## role list (bool active = false)

Shows all roles that will be assigned by `role assign`. If active is set to true, shows all roles.