### Creating a new Extension
Forestual 2 features a powerful and simple extension system which allows external developers to add missing features.  
The purpose of this guide is to help you developing an extension on your own.
#### 1. Dependencies
If you plan to create an extension for the __latest version__ of Forestual 2 then download the latest version of the Core. You can either build and compile it yourself from the [repository](https://github.com/festivaldev/Forestual-2-Core) or download a pre-compiled version from the `Dependencies` folder in each repository.  

If you plan to create an extension for __any other version__ of Forestual 2 then download the corresponding version of the Core pre-compiled from the `Dependencies` folder in the tag version branch of the client or the server.  
>For example the Core for Forestual 2 Version 2.1.13-beta would be found in  
><https://github.com/festivaldev/Forestual-2/tree/2.1.13-beta/Dependencies>.

#### 2. Preparing the Project
Create a new Project in Visual Studio (or whatever IDE you're using) and create a new `Class Library (.dll) Project`.  

_For the time being, Forestual 2 is running entirely on `.NET Framework 4.6.1` so using a lower framework version might result in the extension not being compatible with Forestual 2._  

Import the `Forestual-2-Core-CS.dll` and whatever libraries your extension might depend on and create a new public class called `Extension`. The class should implement from `F2Core.Extension.IExtension`. Your code should now look something like this:
```csharp
using F2Core.Extension;

namespace YourExtension
{
    public class Extension : IExtension
    {
    
    }
}
```

#### 3. Implementing the Basic Extension Structure
At this point in time, your compiler should show some errors because the `IExtension` interface isn't fully implemented. Your extension is missing what we call the __Basic Extension Structure (BES)__.
The easiest method to add the BES is to implement the `IExtension` automatically and many IDEs support this feature.  
However, if you're not able to add the BES automatically you can use the following template:  
>We try keeping this template up to date but errors might occur anyways.  
>Usually your IDE should show which functions/fields are still missing.

```csharp
public string Author { get; }
public bool ClientInstance { get; }
public string CompatibleForestualVersion { get; } = "Any";
public string Description { get; }
public bool Disabled { get; set; }
private List<Listener> ServerListeners_ = new List<Listener>();
public IEnumerable<Listener> ServerListeners => ServerListeners_;
private List<Listener> ClientListeners_ = new List<Listener>();
public IEnumerable<Listener> ClientListeners => ClientListeners_;
public string Name { get; }
public string Namespace { get; }
public bool StorageNeeded { get; } = false;
public string StoragePath { get; set; }
public string Path { get; set; }

public F2Core.Compatibility.Version Version { get; } = new F2Core.Compatibility.Version {
    Major = 1,
    Minor = 0,
    Patch = 0,
    Suffix = VersioningProfiler.Suffixes.none,
    Commit = "",
    ReleaseDate = "17w5",
    SupportedVersion = VersioningProfiler.Lowest.ToMediumString()
};

public void RegisterServerListener(Delegate @delegate, Event @event) {
    ServerListeners_.Add(new Listener(@event, @delegate, this.Namespace));
}

public void RegisterClientListener(Delegate @delegate, Event @event) {
    ClientListeners_.Add(new Listener(@event, @delegate, this.Namespace));
}

public void OnEnable() { }

public void OnRun() { }

public void OnDisable() { }
```
>Note: The functions `RegisterServerListener()` and `RegisterClientListener()` are optional.