> [!WARNING]
> Ensure you have created a `VoidPlugin` class, [linked here](https://github.com/Void-Crew-Modding-Team/VoidManager/wiki/VoidPlugin-Class), otherwise commands will not be loaded!

## Creation
Public Commands are created using classes which inherit from `VoidManager.Chat.Router.Command.PublicCommand`. No initialization is required, as the manager will find and instantiate all PublicCommand classes.

> [!IMPORTANT]
> Commands created using `PublicCommand` can be executed by **any** player using the prefix `!` **if you are hosting the session**

PublicCommand classes require 3 method overrides for command aliases (command names), the command description, and the function for execution.
```c#
class MyCommand : PublicCommand
{
    //mandatory overrides
    public override string[] CommandAliases()
    {
        return new string[] { "MyCommand", "MC" } ;
    }

    public override string Description()
    {
        return "A brief and concise description";
    }

    public override void Execute(string arguments, int sender)
    {
        //Code for execution...
    }

    //optional overrides
    public override string[] UsageExamples()
    {
        return base.UsageExamples();
    }
}
```

> [!NOTE]
> `PublicCommand` is different from `ChatCommand` with: `public override void Execute(string arguments, int sender)`
>
> `int sender` - Contains the player id of whoever sent the command

## Breakdown
The `CommandAliases()` method provides Void Manager with all aliases for usage. For the example below, any user typing in `!firstAlias` or `!alias2` would trigger the `Execute(string arguments, int sender)` function, providing any extra text as arguments and the id of the message sender as the sender id. Command aliases registered in Void Manager and typed in by users are compared in lowercase.
```c#
public override string[] CommandAliases()
{
    return new string[] { "firstAlias", "alias2" } ;
}
```
The `Description()` method provides a string for the `!help` command, which will display the command names alongside the description.
```c#
public override string Description()
{
    return "A brief and concise description";
}
```
The `Execute(string arguments, int sender)` function executes code. Text following the command is provided in the arguments string. If the user were to type `!firstalias arg1 arg2`, the function will be fed `arg1`, `arg2` and the player id of the sender.
```c#
public override void Execute(string arguments, int sender)
{
    //Code for execution...
}
```