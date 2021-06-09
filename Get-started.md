# Get started

First of all, you should know about `CommandsService`. This is main service that provides powerful interface for creating commands.
You should initilize it with `ITelegramBotClient` and then register commands. You can register commands by using method `RegisterCommands<T>()`, where you should set type that extends `CommandsBase`.

## Example
```csharp
ITelegramBotClient client = new TelegramBotClient("YOUR_TOKEN_HERE");
var service = new CommandsService(client);
service.RegisterCommands<SomeCommandsClassThatExtendsCommandBase>();
```
If you have command class where constructor has parameters, you should set `IServiceProvider` that contains all parameters for constructor.

## Example
```csharp

public async Task RunBotAsync()
{
    var client = new TelegramBotClient("YOUR_TOKEN_HERE");
    var service = new CommandsService(client);

    service.RegisterCommands<Commands>(new ServiceCollection()
        .AddSingleton(typeof(int), 1)
        .BuildServiceProvider());
}

public class Commands : CommandsBase
{
    public Commands(int arg)
    {
    
    }

    //Your commands here…
}
```

If you have more than one command class, you can create `CommandsServices` collection.

```csharp
public class CommandsServices : IEnumerable<CommandsService>
```

Why I should use this collection? If you create a lot of services and you upload them to Telegram, in chat will display only last command class's commands.

## Example of non-using collection

```csharp
public async Task RunBotAsync()
{
    var client = new TelegramBotClient("YOUR_TOKEN_HERE");
    var service1 = new CommandsService(client);
    var service2 = new CommandsService(client);

    service1.RegisterCommands<Commands1>();    
    service2.RegisterCommands<Commands2>();

    await service1.UploadCommandsAsync();
    await service2.UploadCommandsAsync();

    //Some code here…
}
```

## Example of right-using collection

```csharp
public async Task RunBotAsync()
{
    var client = new TelegramBotClient("YOUR_TOKEN_HERE");
    var collection = new CommandsServices(client);
    
    collection.CreateService<Commands1>();
    collection.CreateService<Commands2>();

    await colletion.UploadCommandsAsync();

    //Some code here…
}
```