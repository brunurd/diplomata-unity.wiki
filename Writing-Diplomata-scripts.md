Diplomata is created to be used inside a Unity project as scripts, for use Diplomata in any script just import `LavaLeak.Diplomata`.

```C#
using "LavaLeak.Diplomata";
```

## JSON's

All the project static data will be stored in the folder `Assets/Resources/Diplomata/` in JSON's files and will be loaded in the game on the first call of `DiplomataManager.Data` or `DiplomataManager.PreLoadData()`.

## Diplomata Manager

Diplomata Manager is the runtime static class where is the in-game data and a lot of methods to manage that data. 
