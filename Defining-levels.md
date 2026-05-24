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
    <td>Access to the <a href="https://minecraft.wiki/w/Game_mode_switcher" target="_blank">Game mode switcher</a>, F3+N and Operator Utilities</td>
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

## Defining levels using LuckPerms meta
By default, OperatorLevel uses LuckPerms' meta system to define the levels.
Using LuckPerms' meta system is preferred over the permission system.

To use this feature the `luck-perms-meta` config option must be set to `true`.
```toml
# Use LuckPerms' meta system to define levels.
# Will fallback to a permission based system if LuckPerms isn't available.
luck-perms-meta = true
```

### Setting the meta
This can be done using either commands or with the LuckPerms' web editor

For example the command giving the group `admin` operator level 4 would look like this:
`/lp group admin meta set operatorlevel 4`

Or by using the web editor:

![LuckPerms Web Editor](https://github.com/user-attachments/assets/81455a04-5d55-461f-aecd-b1c3e5162b60)


> [!NOTE]
> You may need to run the `/webhooklogger reload` command after making changes for the level to update.
> This is especially true when making meta changes to the groups.

## Defining levels using permissions
OperatorLevels also includes a permission based system to define the levels. The permissions are in the following format: `operatorlevel.level.x`. 

To use this feature the `luck-perms-meta` config option must be set to `false`.
```toml
# Use LuckPerms' meta system to define levels.
# Will fallback to a permission based system if LuckPerms isn't available.
luck-perms-meta = false
```

> [!IMPORTANT]
> Remember to reload the plugin after changing the configuration.

For example to give a player access to the [game mode switcher](https://minecraft.wiki/w/Game_mode_switcher) you'd want to give them the permission `operatorlevel.level.2`.

> [!NOTE]
> You may need to run the `/operatorlevel reload` command after modifying levels for the changes to apply.