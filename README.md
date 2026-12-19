# Barotrauma: Easy Outposts

This is a C# mod for Barotrauma that aims to make interacting with outposts require less walking.

## Development

Instructions from the mod template: https://github.com/Luatrauma/LuaCsModTemplate/blob/master/README.md

To update the mod, follow the steps below:

 1. Run `dotnet restore` to update Barotrauma references.
 2. Go through the "Patches" folder of each project in this mod and compare with the original vanilla code that is being patched. Viewing decompiled vanilla code works (remember to decompile with different profiles: server/client), or you can view the quick links below.
    - [CampaignMode.cs (Shared)](https://github.com/FakeFishGames/Barotrauma/blob/master/Barotrauma/BarotraumaShared/SharedSource/GameSession/GameModes/CampaignMode.cs)
    - [CharacterHUD.cs (Client)](https://github.com/FakeFishGames/Barotrauma/blob/master/Barotrauma/BarotraumaClient/ClientSource/Characters/CharacterHUD.cs)
    - [Character.cs (Shared)](https://github.com/FakeFishGames/Barotrauma/blob/master/Barotrauma/BarotraumaShared/SharedSource/Characters/Character.cs)
    - [Character.cs (Client)](https://github.com/FakeFishGames/Barotrauma/blob/master/Barotrauma/BarotraumaClient/ClientSource/Characters/Character.cs)
 3. Run `dotnet build --configuration Release` which should update your local copy if your `Build.props` is made correctly.
 4. Test that you can use the mod in single-player and multi-player.
 5. Publish the mod.
