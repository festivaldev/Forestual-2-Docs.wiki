### Command Handling (Validating)
There are three types of __commands__ in Forestual 2 - _primary commands_, _secondary commands_ and _tertiary commands_.  
> The examples use `content` (a string containing the input) and `this` (the extension parsing the command).

***
#### Primary Commands
Primary commands are commands without parameters like `/disconnect` or `/extensions`.  
The default way to validate these commands is:
```csharp
var IsCommand = content == "/command";
```
Forestual 2 recommends validating these commands like this:
```csharp
var IsCommand = CommandParser.IsMatch(content, "command", this);
```
***
#### Secondary Commands
Secondary commands are commands with optional parameters like `/join [channel]` or `/ping [id]`.
The default way to validate these commands is:
```csharp
var IsCommand = content.StartsWith("/command");
```
Forestual 2 recommends validating these commands like this:
```csharp
var IsCommand = CommandParser.IsMatch(content, "command( .+)?", this);
```
***
#### Tertiary Commands
Tertiary commands are commands with required (and optional) parameters like `/kick <id>` oder `/bann <id> [reason]`.
The default way to validate these commands is:
```csharp
var IsCommand = content.StartsWith("/command ");
```
Forestual 2 recommends validating these commands like this:
```csharp
var IsCommand = CommandParser.IsMatch(content, "command( .+)+", this);
```
***
#### Why is Forestual 2 recommending this?
The answer to this question is simple: __Validating commands using the `CommandParser` is more strict__.

|Command Type|Valid Command|Validated Commands (default)|Validated Commands (CommandParser)|
|---|---|---|---|
|Primary|`/shutdown`|`/shutdown`|`/shutdown`|
|Secondary|`/sh [user]`|`/shutdown`, `/sh`, `/sh [user]`, `/showprofile`, etc.|`/sh`, `/sh [user]`|
|Tertiary|`/showProfile <user>`|`/showProfile <user>`, `/showProfile `|`/showprofile <user>`, `/showProfile <user>`|

The table above underlines the problem with using the default way. Especially when validating secondary commands the default way accepts way more commands than it should leading to parsing errors and unintendend exceptions. The `CommandParser` is more strict while being more flexible (paradoxical) as it validates only the correct commands while even ignoring cases (if specified).  

> The `CommandParser` uses Regex to validate commands. The above examples could be specified even more by restricting the number of parameters etc.  
> Notice that the `CommandParser` pattern does not contain the leading slash `/`. That's because other "command defining chars" can be specified as an optional parameter.  

But there are even more benefits. For example when two or more extensions use the same command, the `CommandParser` can still validate the intended command when prefixing it with the LNP (last namespace part) without additional effort by the developer. For example `/start` would be validated by both extension, `/perftest:start` only by the extension _perftest_.
***
### Command Handling (Parsing)
For the time being, Forestual 2 doesn't include methods to _parse_ commands. It can only _validate_ commands so far. To parse commands please refer to functions like `string.Split()` or `string.Remove()` while we're [solving this issue (Core/#1)](https://github.com/festivaldev/Forestual-2-Core/issues/1).