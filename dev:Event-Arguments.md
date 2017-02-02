## Event Arguments (Dynamic Events)
##### `F2Core.EventArguments`
Event Arguments are used to define dynamic [[events|dev:Event]] fired by extensions.
***
### Construction
```
EventArguments(string handler)
```
```
EventArguments(string handler, string invoker)
```
```
EventArguments(string handler, string invoker, params object[] params)
```
* `string` __handler__  
    The name/handler of this event. Should start with the namespace of the extension.
* `string` __invoker__  
    The namespace of the extension invoking this event. Not necessary when the event is handled by the same extension.
* `object[]` __params__  
    Parameters to be sent with this event.

***
### Properties
* <s>`object` __CallbackReturn__</s>  
    Obsolete.
* `string` __EndpointId__  
    The id of the client sending the event.
* `string` __EventHandler__  
    The name/handler of this event. Should start with the namespace of the extension.
* `string` __Invoker__  
    The namespace of the extension invoking this event.
* `object[]` __Parameters__  
    Parameters sent with this event.

***
### Methods
#### string ToClient()
```
string ToClient()
```
Converts this event into a string eligable to be sent from the server.

***
#### string ToServer()
```
string ToServer()
```
Converts this event into a string eligable to be sent from a client.  
>Note: The result of these functions might be the same but the way it is created is different.  
>Calling `ToClient()` in a client instance will fail and vice-versa `ToServer()` fails when called in a server instance.  

***
### Examples
The following example creates an event called `ml.festival.demo.request` after entering `/demo <id>` in the console which gets sent to the specified client.  
When the client receives the event, an event called `ml.festival.demo.answer` containing the current time is sent back and the time is printed to the server console.
```csharp
[...]

public void OnEnable() {
    RegisterServerListener(new OnConsoleInputReceived(ConsoleInputReceived), Event.ConsoleInputReceived);
    RegisterServerListener(new OnServerDynamicEvent(ServerDynamicEvent), Event.Dynamic);
    RegisterClientListener(new OnClientDynamicEvent(ClientDynamicEvent), Event.Dynamic);
}

public delegate void OnConsoleInputReceived(string input);

public void ConsoleInputReceived(string input) {
    if (CommandParser.IsMatch(input, "demo .+", this)) {
        var Id = input.Remove(0, 6);
        var Packet = new EventArguments("ml.festival.demo.request");
        ExtensionPool.Server.SendPacketTo(Id, Packet.ToClient());
    }
}

public delegate void OnClientDynamicEvent(EventArguments e);

public void ClientDynamicEvent(EventArguments e) {
    if (e.EventHandler == "ml.festival.demo.request") {
        var Packet = new EventArguments("ml.festival.demo.answer", "", DateTime.Now.ToShortTimeString());
        ExtensionPool.Client.SendPacketToServer(Packet.ToServer());
    }
}

public delegate void OnServerDynamicEvent(EventArguments e);

public void ServerDynamicEvent(EventArguments e) {
    if (e.EventHandler == "ml.festival.demo.answer") {
        ExtensionPool.Server.PrintToConsole($"The client {e.EndpointId} received the event at {e.Parameters[0]}.", Color.Black);
    }
}
```
>The example is using `CommandParser.IsMatch()` to check the command. See [[Command Handling|dev:Command Handling]] why this is useful.