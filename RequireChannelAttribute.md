# RequireChannelAttribute

The `RequireChannelAttribute` inherits `PreconditonAttribute` and only allows commands in your Bot or whole modules only to be executed by users with a ceratain role.
```cs
[Command("ping")]
[RequireChannelAttribute(279248322131263488)]
public async Task PingAsync()
{
	await ReplyAsync("pong");
}
```

## Additional Information

You can also add multiple role ids to the parameter. Which would mean that the command/module can be executed by a user who has one of the roles.

```cs
[Command("ping")]
[RequireChannelAttribute(279248322131263488,353173638897336320)]
public async Task PingAsync()
{
	await ReplyAsync("pong");
}
```

If you want the command/module only to be executed by users where all roles match add
`MatchAllRoles = true` in your `RequireChannelAttribute`.

