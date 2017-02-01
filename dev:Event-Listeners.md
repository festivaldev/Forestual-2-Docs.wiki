### Event Listeners
##### `F2Core.Extension.EventListener`
Event Listeners are used to react on specific [[events|dev:Event]] fired by the server or the client.
***
#### Construction
```
Listener(F2Core.Event e, System.Delegate @delegate, string @namespace)
```
* `F2Core.Event` __e__  
    The event the listener is waiting for.
* `System.Delegate` __@delegate__  
    The delegate that should be invoked when the event gets fired.
* `string` __@namespace__  
    Should be the namespace of the extension registering the listener.

***
#### Properties
* `F2Core.Event` __Event__  
    The event the listener is waiting for.
* `System.Delegate` __Delegate__  
    The delegate that should be invoked when the event gets fired.
* `string` __ExtensionNamespace__  
    The namespace of the extension registering the listener.