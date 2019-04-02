The `InteractivityService` has different constructors which let you enable different modules and settings.
## Basic Setup
Create a new instance of the `InteractivityService` class an as constructor argument pass in your `DiscordSocketClient`
```cs
var interactivity = new InteractivityService(YourDiscordSocketClient);
```
As for the next step you need to enable [Dependency Injection](https://discord.foxbot.me/latest/guides/commands/dependency-injection.html) if you haven't yet and pass in your `InteractivityService` instance. Then you can inherit from the `Interactivity` class on all your command modules
```cs
public class Commands : Interactivity
{
...
}
```
Now you are able to use all the basic features of this Addon.
- ReplyAndDeleteAsync
- ReplyAndDeleteFileAsync
- ReplyPaginatorAsync
- WaitForMessageAsync
- WaitForReactionAsync
- GetUptime
- GetBotAuthor
- GetCopyrightInfo

If you are out of `Context` you will find these methods either on your `InteractivityService` instance or as an extension method on your `IMessageChannel`.

## Custom Settings
Sometimes you want to change the default values of your `InteractivityService` instance. You can simply do that by passing an `InteractivityServiceConfig` instance as the constructor parameter. Still you need to give the `InteractivityServiceConfig` your `DiscordSocketClient` instance, after that you can change all the properties of the config.
```cs
var interactivity = new InteractivityService(new InteractivityServiceConfig
{
     DiscordClient = YourDiscordSocketClient
     ...
});
```
## Enable the Profanity detection
In order to enable this module you need to pass in an `ProfanityHandlerConfig` instance as the second parameter of your `InteractivityServiceConfig` constructor. This will also allow you to change the behaviour of the detection system.
 ```cs
var interactivity = new InteractivityService(new InteractivityServiceConfig
{
     DiscordClient = YourDiscordSocketClient
     ...
}, new ProfanityHandlerConfig
{
     ...
}
);
 ```
After that you can subscribe to the `ProfanityAlert` event on your `InteractivityService` instance.
```cs
interactivity.ProfanityAlert += ProfanityAlert;
...
internal static Task ProfanityAlert(ProfanityResult arg)
{
     ...
}
```
The `ProfanityResult` contains information about what the system triggered and which conditions got satisfied. Also you get the original `SocketMessage`.

You can also manually get the rating for a string. If you don't want the profanity filter to scan new messages add `ScanNewMessages = false` in the `ProfanityHandlerConfig`.

```cs
var result = interactivity.GetProfanityRating(TheStringToBeRated);
```

## Enable the Spam detection

In order to enable this module you need to add this `SpamDetection = true` to your `InteractivityServiceConfig` where you can also set the `SpamCount` and `SpamDuration`.

```cs
var interactivity = new InteractivityService(new InteractivityServiceConfig
{
     DiscordClient = YourDiscordSocketClient,
     SpamDetection = true
});
```

After that you can subscribe to the `SpamDetected` event on your `InteractivityService` instance.

```cs
interactivity.SpamDetected += SpamDetected;
...
internal static Task SpamDetected(SocketGuildUser arg1, List<SocketUserMessage> arg2)
{
     ...
}
```

The `SocketGuildUser` parameter gives you the user who spammed messages, where the `List<SocketUserMessage>` parameter gives you all messages that are captured and count towards the spam.