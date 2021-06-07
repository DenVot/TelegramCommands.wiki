# Get started

First of all, you should know about `CommandsService`. This is main service that provides powerful interface for creating commands.
You should initilize it with `ITelegramBotClient` and then register commands. You can register commands by using method `RegisterCommands<T>()`, where you should set type that extends `CommandsBase`.

## Example
```csharp
ITelegramBotClient client = new TelegramBotClient("YOUR_TOKEN_HERE");
var service = new CommandsService(client);
service.RegisterCommands<SomeCommandsClassThatExtendsCommandBase>();
```
