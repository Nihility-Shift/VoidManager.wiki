> [!WARNING]
> Ensure you have created a `VoidPlugin` class, [linked here](https://github.com/Void-Crew-Modding-Team/VoidManager/wiki/VoidPlugin-Class), otherwise commands will not be loaded!

## Creation

Chat Commands are created using classes which inherit from `VoidManager.Chat.Router.Command.ChatCommand`. No initialization is required, as the manager will find and instantiate all ChatCommand classes.

> [!IMPORTANT]
> Commands created using `ChatCommand` can only be executed by the **local** player using the prefix `/`

ChatCommand classes require 3 method overrides for command aliases (command names), the command description, and the function for execution.
```c#
class MyCommand : ChatCommand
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

    public override void Execute(string arguments)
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
## Breakdown
The `CommandAliases()` method provides Void Manager with all aliases for user usage. For the example below, the user typing in `/firstAlias` or `/alias2` would trigger the `Execute(string arguments)` function, providing any extra text as arguments. Command aliases registered in Void Manager and typed in by the user are compared in lowercase.
```c#
public override string[] CommandAliases()
{
    return new string[] { "firstAlias", "alias2" } ;
}
```
The `Description()` method provides a string for the `/help` command, which will display the command names alongside the description.
```c#
public override string Description()
{
    return "A brief and concise description";
}
```
The `Execute(string arguments)` function executes code. User text following the chat command is provided in the arguments string. If the user were to type `/firstalias arg1 arg2`, the function will be fed `arg1` and `arg2`.
```c#
public override void Execute(string arguments)
{
    //Code for execution...
}
```