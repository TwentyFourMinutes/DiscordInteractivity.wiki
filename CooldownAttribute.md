# CooldownAttribute

The `CooldownAttribute` inherits `PreconditonAttribute` and enables cooldowns for each command in your Bot or whole modules.
```cs
[Command("ping")]
[Cooldown(4, 2, CooldownMeasure.Minutes)]
public async Task PingAsync()
{
	await ReplyAsync("pong");
}
```

This would mean that a user can use this command 4 times in 2 minutes. Also you should always keep the `CooldownAttribute` the last attribute you add to the command/class. Otherwise users could be added to the list without having permissions to even execute the command.

## Additional Information

This Attribute has an automatic List flush in the background to prevent unnecessary memory usage. If you do not want this behaviour add `IsToBeCleared = false` in your `CooldownAttribute`. 

Also there is an `UserOnCooldown` event on the `CooldownAttribute` class which fires when a User tries to execute a command but is on cooldown. It contains two parameters where the first one contains information about the `CooldownAttribute` itself and the `TimeSpan` when the user is able to execute this command again.

```cs
CooldownAttribute.UserOnCooldown += UserOnCooldown;
...
public static async Task UserOnCooldown(CooldownAttribute arg1, TimeSpan arg2)
{
    ...
}
```
