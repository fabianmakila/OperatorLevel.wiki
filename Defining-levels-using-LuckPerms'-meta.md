OperatorLevel includes the ability to define operator levels using LuckPerms' meta system instead of permissions.
This is more performant than the permission check and is recommended to be used over the permissions.

To use this feature you must enable the `luckPermsMeta` config option.
```yml
# Use LuckPerms' meta system instead of permissions to define levels.
luckPermsMeta: true
```

> [!TIP]
> Remember to reload the plugin after changing the configuration.

## Setting the meta
This is done almost the same way as setting permissions and can be done using both command or the LuckPerms' web editor.

For example the command giving the group `admin` operator level 4 would look like this:
`/lp group admin meta set operatorlevel 4`

Or by using the web editor:

![LuckPerms Web Editor](https://github.com/user-attachments/assets/81455a04-5d55-461f-aecd-b1c3e5162b60)