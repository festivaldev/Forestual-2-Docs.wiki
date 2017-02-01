### Event Arguments (Dynamic Events)
##### `F2Core.EventArguments`
Event Arguments are used to define dynamic [[events|dev:Event]] fired by extensions.
***
#### Construction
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
#### Properties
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
#### Methods
```
string ToClient()
```
Converts this event into a string eligable to be sent from the server.
```
string ToServer()
```
Converts this event into a string eligable to be sent from a client.  
>Note: The Result of these functions might be the same but the way it is created is different.  
>Calling `ToClient()` in a client instance will fail and vice-versa `ToServer()` fails when called in a server instance.