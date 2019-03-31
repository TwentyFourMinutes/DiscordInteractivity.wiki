# WaitFor

There are two useful methods which let you wait for a user reaction or a user message in a specific channel. You can specify the timeout `TimeSpan` as the last parameter of the method if you want to override the default one that is set in the `InteractivityServiceConfig`. If you want to specify the channel in which it should wait for, then use the extension method on the `IMessageChannel`.

## WaitForReactionAsync

This method lets you wait for an reaction in a channel, which was added by a specific user.
```cs
var result = await WaitForReactionAsync(UserToWaitFor);
```

The result contains informations if the waiting timed out or if the user reacted to a message. It also contains the original `SocketReaction`. 

## WaitForMessageAsync

This method lets you wait for a message in a channel, which was send by a specific user.

```cs
var result = await WaitForMessageAsync(UserToWaitFor);
```

The result contains informations if the waiting timed out or if the user send a message to the channel. It also contains the original `SocketMessage`. 

