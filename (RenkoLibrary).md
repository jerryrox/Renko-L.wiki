## RenkoLibrary
> https://github.com/jerryrox/Renko-L/blob/master/RenkoLibrary.cs

Simply contains metadata about the library, rather than having some features for itself.

This class also provides two methods for quick initialization of some modules.  
Normally, you'd only use the following members:
```csharp
public const string GithubLink = "https://github.com/jerryrox/Renko-L";

and

public static void Initialize(bool includePluginModules)
```

Calling the Initialize method will automatically init all modules that require initialization.  
_Exceptionally, the IAPManager must be initialized manually, as it requires few parameters on init._