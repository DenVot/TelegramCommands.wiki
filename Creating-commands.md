# How to create commands by this stuff?

I showed you `CommandsBase` class. So let's talk about this class. Each class in wich you want create bot commands must extends `CommandsBase` class. `CommandsBase` class contains `CommandContext` wich contains all data needed to create commands.

Each command must have `CommandAttribute`. And each command mustn't have any parameters. This is neccesary to indicate command void.

## Example

```csharp
public class Commands : CommandsBase
{
    [Command("Ping", "Replies \"Pong\"")]
    public async void PongCommand()
    {
        await Context.ContextClient.SendTextMessageAsync(Context.Chat, "Pong");
    }
}
```
# Some usefull void-s

CommandsBase contains some useful void-s to dialogue with someone.

```csharp
protected string WaitReply(Message message, TimeSpan waitTime);

protected CallbackQuery WaitCallback(Message message, TimeSpan waitTime);

protected InlineQuery WaitInline(Message message, TimeSpan waitTime);
```