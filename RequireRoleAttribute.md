# RequireRoleAttribute

The `RequireRoleAttribute` inherits `PreconditonAttribute` and only allows commands in your Bot or whole modules only to be executed in certain channels.
```cs
[Command("ping")]
[RequireChannelAttribute(279248322131263488)]
public async Task PingAsync()
{
	await ReplyAsync("pong");
}
```

## Additional Information

You can also add multiple channel ids to the parameter. Which would mean that the command/module can be executed in one of the channels.

```cs
[Command("ping")]
[RequireChannelAttribute(279248322131263488,353173638897336320)]
public async Task PingAsync()
{
	await ReplyAsync("pong");
}
```

