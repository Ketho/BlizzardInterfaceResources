# BlizzardInterfaceResources
Global resources extracted from World of Warcraft for development purposes.
* Dumped from the [KethoDoc](https://github.com/Ketho/KethoDoc) addon
* [GlobalStrings](https://github.com/Ketho/WowDoc/blob/master/Projects/UpdateResources/GlobalStrings.lua) and [AtlasInfo](https://github.com/Ketho/WowDoc/blob/master/Projects/UpdateResources/AtlasInfo.lua) are downloaded from [wago.tools](https://wago.tools/db2/GlobalStrings)
* Templates and mixins are [parsed](https://github.com/Ketho/WowDoc/blob/master/Projects/DumbXmlParser/init.lua) from FrameXML
```lua
GetBuildInfo() => "1.60.2", "71567", "Dec 17 2026", 16002
```
```lua
IsPublicBuild() => true
IsTestBuild() => true
IsBetaBuild() => false
WOW_PROJECT_ID => WOW_PROJECT_CAMELOT (18)
LE_EXPANSION_LEVEL_CURRENT => LE_EXPANSION_CLASSIC (0)
GetGameFamily() => "mainline"
GetGameType() => "forever"
```
![](https://raw.githubusercontent.com/Ketho/BlizzardInterfaceResources/live/Resources/WidgetHierarchy.png)
