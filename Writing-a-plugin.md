ViLA is built on plugins, and without great plugins ViLA wouldn't really be a thing. Ultimately you'll have to decide what your plugin will do, but once you do this page should help you out.

## Plugins must be .NET 5 class libraries

No exceptions here. If you're not sure how to do this:

 - [Visual Studio](https://docs.microsoft.com/en-us/dotnet/core/tutorials/library-with-visual-studio)
 - [Console/Terminal](https://docs.microsoft.com/en-us/dotnet/core/tutorials/library-with-visual-studio-code)

Make sure you install the [.NET 5 SDK](https://dotnet.microsoft.com/download) if you haven't already.

## Plugins must contain a class which inherits `ViLA.PluginBase`

[`ViLA.PluginBase`](https://github.com/charliefoxtwo/ViLA-PluginBase) is a [NuGet package](https://www.nuget.org/packages/ViLA.PluginBase/) which contains the base class that all plugins must inherit.

## The constructor

If you like, your plugin class may have a **parameterless** constructor. However, it's important to understand that `SendData` and `LoggerFactory` will both be null at the time the constructor is called.

## The `Start` method

The `Start` method should start a thread that runs your plugin in the background, and then return whether or not that start was successful.

Don't do this:
```
public override async Task<bool> Start()
{
    // BAD! DO NOT DO THIS
    while (true) { ... }
}
```

Instead, consider:
```
public override async Task<bool> Start()
{
    ThreadPool.QueueUserWorkItem(...);
    return true;
}
```

## Examples

For an example of a plugin, check out [DCS-BIOS Reader](https://github.com/charliefoxtwo/ViLA-DCS-BIOS-Reader).