### Basic Extension Structure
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