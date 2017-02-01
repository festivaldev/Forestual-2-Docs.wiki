### Event
##### `F2Core.Event`
Events are fired by the server or the client when a specific action happened. Events are handled by [[Event Listeners|dev:Event Listeners]].
***
#### Values
* __Event.ChannelClosed__  
    Fired when a channel gets closed.
* __Event.ChannelCreated__  
    Fired when a channel gets created.
* __Event.ClientBalanceChanged__  
    Fired when the balance of a client changes.
* __Event.ClientChannelChanged__  
    Fired when a client changes a channel.
* __Event.ClientConnect__  
    Fired before a client connects.
* __Event.ClientConnected__  
    Fired when a client connected.
* __Event.ClientDisconnected__  
    Fired when a client disconnected.
* __Event.ClientMessageReceived__  
    Fired when a client sends a message.
* __Event.ClientRankChanged__  
    Fired when the rank of a client changes.
* __Event.ConnectionEstablished__  
    Fired when the server established a new connection.
* __Event.ConsoleInputReceived__  
    Fired when the server registered a console input.
* __Event.Dynamic__  
    Fired when external events are invoked. Read more about [[Dynamic Events|dev:Event Arguments]].
* __Event.PunishmentExceeded__  
    Fired when a punishment exceeded.
* __Event.PunishmentRecorded__  
    Fired when a new punishment is recorded.
* __Event.ServerStarted__  
    Fired when the server started.
* __Event.ServerStopped__  
    Fired when the server stopped.

***
#### Delegate Parameters
Events contain additional information about what has happened. This information is submitted to the extension via parameters to the delegate.  
In order for your event handler to work correctly, your delegate signature __has to be correct__.

|Event|Delegate Signature|Parameters|
|---|---|---|
|`ChannelClosed`|`delegate void OnChannelClosed(string id);`|__id__: Id of the closed channel.|
|`ChannelCreated`|`delegate void OnChannelCreated(string id);`|__id__: Id of the created channel.|
|`ClientBalanceChanged`|`delegate void OnClientBalanceChanged(string id, long balance);`|__id__: Id of the client.<br/>__balance__: Balance of the client.|
|`ChannelChannelChanged`|`delegate void OnClientChannelChanged(string accountId, string channelId);`|__accountId__: Id of the client.<br/>__channelId__: Id of the channel.|
|`ClientConnect`|`delegate void OnClientConnect(string address, string id, string parameters);`|__address__: IP address of the client.<br/>__id__: Id of the client.<br/>__parameters__: Connect parameters.|
|`ClientConnected`|`delegate void OnClientConnected(string id);`|__id__: Id of the client.|
|`ClientDisconnected`|`delegate void OnClientDisconnected(string id);`|__id__: Id of the client.|
|`ClientMessageReceived`|`delegate void OnClientMessageReceived(string id, string content);`|__id__: Id of the client.<br/>__content__: Content of the message.|
|`ClientRankChanged`|`delegate void OnClientRankChanged(string accountId, string rankId);`|__accountId__: Id of the client.<br/>__rankId__: Id of the new rank.|
|`ConnectionEstablished`|`delegate void OnConnectionEstablished(string address, string id, string parameters, string password);`|__address__: IP address of the client.<br/>__id__: Id of the client.<br/>__parameters__: Connect parameters.<br/>__password__: Encrypted password.|
|`ConsoleInputReceived`|`delegate void OnConsoleInputReceived(string input);`|__input__: Input from the console.|
|`Dynamic`|`delegate void OnServerDynamicEvent(EventArguments e);`<br/>`delegate void OnClientDynamicEvent(EventArguments e);`|__e__: [[Event Arguments|dev:Event Arguments]].|
|`PunishmentExceeded`|`delegate void OnPunishmentExceeded(Punishment punishment);`|__punishment__: Exceeded punishment.|
|`PunishmentRecorded`|`delegate void OnPunishmentRecorded(Punishment punishment);`|__punishment__: Recorded punishment.|
|`ServerStarted`|`delegate void OnServerStarted(string address);`|__address__: IP address and port of the server.|
|`ServerStopped`|`delegate void OnServerStopped();`|_None_|