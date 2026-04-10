# Barotrauma: Easy Outposts

This is a C# mod for Barotrauma that aims to make interacting with outposts require less walking.

## Development

1. Download "luacsforbarotrauma_refs.zip" from LuaCsForBarotrauma releases: https://github.com/evilfactory/LuaCsForBarotrauma/releases 

- Instructions from the mod template: https://github.com/Luatrauma/LuaCsModTemplate/blob/master/README.md
- The file-folder structure should look like the following:

```
./Refs/Linux/Barotrauma.dll
./Refs/Linux/DedicatedServer.dll
./Refs/Windows/Barotrauma.dll
./Refs/Windows/DedicatedServer.dll
./Refs/OSX/Barotrauma.dll
./Refs/OSX/DedicatedServer.dll
./Refs/0Harmony.dll
./Refs/Farseer.NetStandard.dll
./Refs/Lidgren.NetStandard.dll
./Refs/Mono.Cecil.dll
./Refs/MonoGame.Framework.Linux.NetStandard.dll
./Refs/MonoGame.Framework.MacOS.NetStandard.dll
./Refs/MonoGame.Framework.Windows.NetStandard.dll
./Refs/MonoMod.Common.dll
./Refs/MoonSharp.Interpreter.dll
./Refs/XNATypes.dll
```

You need to edit the Build.props file: 

<ModDeployDir>..\LUATRAMA_DEBUG_LOCALMODS_MYMODDIR\</ModDeployDir>

Replace "..\LUATRAMA_DEBUG_LOCALMODS_MYMODDIR\" with the directory of your mod in "Barotrauma/LocalMods/" 

<AssemblyName>MyModName</AssemblyName>

Replace "MyModName" with a valid assembly name, this should be similar to your mod name but does not need to match. This name should:
- Not include spaces.
- Not include special characters, periods are allowed.
- Use english characters.


2. Set the executable directory for the Launch Configurations (Client, Server).


3. Set your details (modname, files, etc) in Assets/filelist.xml
- Note: All files should be placed under "/Content" and will be copied automatically to "LocalMods/<YourMod>/Content/...".
your "filelist.xml" should list your mods' content files in the format of "%ModDir%/Content/..."
