ViLA is built on plugins, and without great plugins ViLA wouldn't really be a thing. Ultimately you'll have to decide what your plugin will do, but once you do this page should help you out.

## Plugins must be .NET 5 class libraries

No exceptions here. If you're not sure how to do this:

 - [Visual Studio](https://docs.microsoft.com/en-us/dotnet/core/tutorials/library-with-visual-studio)
 - [Console/Terminal](https://docs.microsoft.com/en-us/dotnet/core/tutorials/library-with-visual-studio-code)

Make sure you install the [.NET 5 SDK](https://dotnet.microsoft.com/download) if you haven't already.

## Plugins must contain a `manifest.json` file

The `manifest.json` file should be packaged at the root of your plugin and should resemble the following. Currently only github api links are supported for providing releases. The only required field is `entrypoint`; all other fields are optional.

```json5
{
    "entrypoint": "MyPlugin.dll", // The dll containing your plugin
    "version": "1.0.0", // the version of your plugin
    "releases": "https://api.github.com/repos/charliefoxtwo/ViLA-Sample-Plugin/releases" // github api link to the plugin's releases
}
```

## Plugins must contain a class which inherits `ViLA.PluginBase`

[`ViLA.PluginBase`](https://github.com/charliefoxtwo/ViLA-PluginBase) is a [NuGet package](https://www.nuget.org/packages/ViLA.PluginBase/) which contains the base class that all plugins must inherit.

## The constructor

If you like, your plugin class may have a **parameterless** constructor. However, it's important to understand that `SendData` and `LoggerFactory` will both be null at the time the constructor is called.

## The `Start` method

The `Start` method should start a thread that runs your plugin in the background, and then return whether or not that start was successful.

Don't do this:
```c#
public override async Task<bool> Start()
{
    // BAD! DO NOT DO THIS
    while (true) { ... }
}
```

Instead, consider:
```c#
public override async Task<bool> Start()
{
    ThreadPool.QueueUserWorkItem(...);
    return true;
}
```

## Sending data

There are multiple methods that can be used to send data back to ViLA. These are:
 - `SendData` : sends int/long data
 - `SendString` : sends string data
 - `SendFloat` : sends single-precision floating-point data
 - `SendBool` : sends boolean data
 - `SendTrigger` : sends simply the id

Calling any one of these for your data will send the data back to ViLA for processing. Generally you should only be calling one.

## Publishing your plugin

Because ViLA has its own dependencies, it's important not to publish your plugin with any clashing dependencies. The easiest way to do this is to [specify a manifest file](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-publish) when running dotnet publish. You can use plugin_manifest.xml in the root of this repository for exactly this purpose.

Check out the [publish command used](https://github.com/charliefoxtwo/ViLA-DCS-BIOS-Reader/blob/2bcdb0fb15f123c156fbdd4274ab92f500b2b9ff/.github/workflows/prerelease-publish.yml#L25) in DCS-BIOS reader to see an example of this.

## Examples

For an example of a plugin, check out the [Sample Plugin](https://github.com/charliefoxtwo/ViLA-Sample-Plugin). For something more practical, check out [DCS-BIOS Reader](https://github.com/charliefoxtwo/ViLA-DCS-BIOS-Reader).