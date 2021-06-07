# About context

`CommandContext` is property in `CommandsBase`, that contains all life-required data for commands.

You shouldn't initilize `CommandContext` wherever in your project, because it intended for using **only** in `CommandBase`.

## Example of using
```csharp
using Telegram.Bot.Attributes;
using Telegram.Bot.Commands;

namespace ContextTest
{
    public class Commands : CommandsBase
    {
        [Command("Ping", "Replies pong")]
        public async void Ping()
        {
            var client = Context.ContextClient;

            await client.SendTextMessageAsync(Context.Chat, "Pong");
        }
    }
}
```

## Class of context:
```csharp
using Telegram.Bot.Types;

namespace Telegram.Bot.Commands
{
    public class CommandContext
    {
        public ITelegramBotClient ContextClient { get; }

        public Chat Chat { get; }

        public User User { get; }        

        public Message Message { get; }

        public CommandContext(ITelegramBotClient client, Chat chat, User user, Message message)
        {
            ContextClient = client;
            Chat = chat;
            User = user;
            Message = message;
        }
    }
}

```