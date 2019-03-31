# PaginatorBuilder

The `PaginatorBuilder` class allows you to create powerful and highly customizable paginated embed messages.

## Basic

You can always use the default settings of the `PaginatorBuilder`. First you need to set the author of the PaginatorBuilder as the first constructor parameter, which is the user who is allowed to use the reactions. The other parameters set the default values of all `Pages` if they do not override it.

```cs
var builder = new PaginatorBuilder(Author)
{
    ...    
};
```

Now you can create your `List<Page>` which contain all the `Pages` of the `Paginator`. The properties of a `Page` will always override the default values in the `PaginatorBuilder` if they are set.

```cs
var pages = new List<Page>
{
	new Page
	{
		...
	}
};
builder.AddPages(pages);
```

You can also add one page at a time or directly set the property. For the last step just send the Paginator to the channel. You can directly override the default timeout if you pass in a `TimeSpan` as the second parameter of the ` ReplyPaginatorAsync` method.

```cs
await ReplyPaginatorAsync(pager.Build());
```
## Custom Settings

You can change the default pager timeout as well as your pager emojis in your `InteractivityServiceConfig` that you pass into your `InteractivityService` [constructor](https://github.com/TwentyFourMinutes/DiscordInteractivity/wiki/InteractivityService#custom-settings).