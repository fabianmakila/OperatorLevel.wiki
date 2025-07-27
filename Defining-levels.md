## Permission levels explained
Permission level is used to describe the permissions a player or a command executor has.

In Java Edition some client-side features are hardcoded behind this permission check.

There are permission levels from 0 to 4. Levels are incremental, meaning level n + 1 allows anything level n allows.

<table>
  <tr>
    <th>Level</th>
    <th>Name</th>
    <th>Explanation</th>
  </tr>
  <tr>
    <td>0</td>
    <td>All</td>
    <td>This is what all players have by default.</td>
  </tr>
  <tr>
    <td>1</td>
    <td>Moderator</td>
    <td>-</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Gamemaster</td>
    <td>Access to the <a href="https://minecraft.wiki/w/Game_mode_switcher" target="_blank">Gamemode Switcher</a>, F3+N and Operator Utilities</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Admin</td>
    <td>-</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Owner</td>
    <td>-</td>
  </tr>
</table>

See the [Minecraft Wiki](https://minecraft.wiki/w/Permission_level) for more information.

## Defining levels using permissions
By default, OperatorLevels uses permissions to define the levels. The permissions are in the following format: `operatorlevel.level.x`.

For example to give a player access to the [Gamemode Switcher](https://minecraft.wiki/w/Game_mode_switcher) you'd want to give them the permission `operatorlevel.level.2`.

> [!IMPORTANT]
> You may need to run the `/operatorlevel reload` command after modifying the permissions for the changes to apply.

## Defining levels using LuckPerms meta
OperatorLevel also includes the ability to define operator levels using LuckPerms' meta system instead of permissions.
This is more performant than the permission check and is recommended to be used over the permissions.

To use this feature you must enable the `luckPermsMeta` config option.
```yml
# Use LuckPerms' meta system instead of permissions to define levels.
luckPermsMeta: true
```

> [!TIP]
> Remember to reload the plugin after changing the configuration.

### Setting the meta
This is done almost the same way as setting permissions and can be done using both command or the LuckPerms' web editor.

For example the command giving the group `admin` operator level 4 would look like this:
`/lp group admin meta set operatorlevel 4`

Or by using the web editor:

![LuckPerms Web Editor](https://github.com/user-attachments/assets/81455a04-5d55-461f-aecd-b1c3e5162b60)


> [!IMPORTANT]
> You may need to run the `/webhooklogger reload` command after making changes to the meta for the level to update.
> This is especially true when making meta changes to the groups.