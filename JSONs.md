# Intro
The following information will be presented in the following format:

| Field | Description |
| --- | ---|
| Key | The key used to reference the property in JSON |
| Type | The value type expected in JSON |
| Required | (True/False) True is a required property, False is an optional property.|
| Default | The default value of this property |
| Value | This is either a list of possible properties or a description of the expected value |

# Shared Properties
These properties are shared by all game data objects.

### Type
Key: Type

Type: String

Required: True

Value:  
- Item
- ItemGroup
- Dish

### ModificationType
Key: ModificationType

Type: String

Required: True

Value:
- NewGDO
- ModifyGDO (Not currently supported)

### UniqueNameID
Key: UniqueNameID

Type: String

Required: True

Value: This is the unique name of your game data object. (Unique within your mod)

### GDOName
Key: GDOName

Type: String

Required: False

Default: ""

Value: This is the internal name of your game data object. I have no idea whats its useful for but it exists.

# Manifest
This file is required defines the basic properties of a mod.

### Author
Key: Author

Type: String

Required: True

Value: This is the name you would like to go by. I use Yariazen for example. It is not my real name, it is simply the name I prefer to use when publishing online content.

### ModName
Key: ModName

Type: String

Required: True

Value: This is the name of your mod. Please try to make sure no other mods are using the same name.

### Debug
Key: Debug

Type: Boolean

Required: False

Default: False

Value: This determines whether you want to debug information to be outputted as the game starts. For workshop releases, please make sure this is set to false. This setting is purely for assisted debugging while in development.

### Dependencies
Key: Dependencies

Type: <String, SemVersion>

Required: True

Default: {}

Value: This describes your mod's dependencies. If the dependencies are not met, then your mod will not be loaded and an error will be logged.

# Item
An Item describes a singular item.

### Properties
Key: Properties

Type: [ItemProperty]

Required: False

Default: []

Value: Properties are components defined by PlateUp to give your game data objects unique properties. More info can be found [here]()

### Materials
Key: Materials

Type: [Material]

Required: False

Default: []

Value: Materials describe how your prefab's components appear visually. Custom Materials can be created by pressing ``` ctrl alt t```.

### Prefab
Key: Prefab

Type: String

Required: False

Default: null

Value: If the value is an integer, it will be interpreted as an ID and the prefab of the game data object with the given ID will be used. If the value is an integer, then the asset will be interpreted as the path of the prefab within your AssetBundle. If this value is null and SidePrefab is provided, then Prefab is set equal to the value of SidePrefab because it is assumed your Item describes a side. If both values are null, then an Error Prefab will be used as a placeholder asset.

### SidePrefab
Key: SidePrefab

Type: String

Required: False

Default: null

Value: If the value is an integer, it will be interpreted as an ID and the prefab of the game data object with the given ID will be used. If the value is an integer, then the asset will be interpreted as the path of the prefab within your AssetBundle. If this value is null, then an Error SidePrefab will be used as a placeholder asset.

### Processes
Key: Processes

Type: [ItemProcess]

Required: False

Default: []

Value: Processes describes the ItemProcesses that this Item can undergo.

### DirtiesTo
Key: DirtiesTo

Type: Item

Required: False

Default: null

Value: This is the result Item provided once a customer has finished eating.

### MayRequestExtraItems
Key: MayRequestExtraItems

Type: [Item]

Required: False

Default: []

Value: No Clue

### SplitSubItem
Key: SplitSubItem

Type: Item

Required: False

Default: null

Value: This is what this Item can split to.

### SplitDepletedItems
Key: SplitDepletedItems

Type: [Item]

Required: False

Default: []

Value: These are the Items left after you've split all the Items out.

### SplitByComponentsHolder
Key: SplitByComponentsHolder

Type: 
  

  "SplitByComponentsHolder": null,
  "RefuseSplitWith": null,
  "DisposesTo": null,
  "DedicatedProvider": null,
  "ExtendedDirtItem": null,
  "ExtraTimeGranted": 0.0,
  "ItemValue": "Small",
  "Reward": 1,
  "MaxOrderSharers": 0,
  "SplitCount": 0,
  "SplitSpeed": 1.0,
  "AllowSplitMerging": false,
  "PreventExplicitSplit": false,
  "SplitByComponents": false,
  "SplitByCopying": false,
  "IsIndisposable": false,
  "ItemCategory": "Generic",
  "ItemStorageFlags": "None",
  "HoldPose": "Generic",
  "IsMergeableSide": false,
  "ColourBlindTag": null,
  "RewardOverride": -1,
  "ID": 0,
  "LegacyID": 0,
  "BaseGameDataObjectID": -1

# ItemGroup

# Dish

# Internal Properties
Don't override these unless you are sure of what you are doing.

### ModID
Name: ModID

Type: String

Value: This is autogenerated from {Author}.{ModName}.

### GameDataObject
Name: GameDataObject

Type: GameDataObject

Value: This object is used internally to translate between KitchenLib and PlateUp.
