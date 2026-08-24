ModMessages are an easy to use implementation of static RPCs, capable of sending messages between modded clients (It can even receive from non-like mods).

```C#
class MyModMessage : ModMessage
{
    //Mandatory override
    public override void Handle(object[] arguments, Player sender)
    {
        //Your code here...
    }
}
```

### Usage:
- Make a class inheriting from the abstract `ModMessage` class.
- Calls are made via ModMessage.Send with the mod GUID, ModMessage class identifier, Recipient(s), and method parameters.
- The GetIdentifier() method will provide the ModMessage class identifier.

Calling
```C#
void MyMethod()
{
    ModMessage.Send("MyMod.GUID", ModMessage.GetIdentifier(typeof(MyModMessage)), RecieverGroup.All, new object[])
}
```