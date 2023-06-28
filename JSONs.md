# Intro
The following information will be presented in the following format:

| Field | Description |
| --- | ---|
| Key | The key used to reference the property in JSON |
| Type | The value type expected in JSON |
| Required | (True/False) True is a required property, False is an optional property.|
| Default | The default value of this property |
| Value | This is either a list of possible properties or a description of the expected value |

# Manifest
This file is required defines the basic properties of a mod.

### Author
| Field | Value |
| --- | --- |
| Key | Author |
| Type | String |
| Required | True |
| Value | This is the name you would like to go by. I use Yariazen for example. It is not my real name, it is simply the name I prefer to use when publishing online content. |

### ModName
| Field | Value |
| --- | --- |
| Key | ModName |
| Type | String |
| Required | True |
| Value | This is the name of your mod. Please try to make sure no other mods are using the same name. |

### Debug
| Field | Value |
| --- | --- |
| Key | Debug |
| Type | Boolean |
| Required | False |
| Default | False |
| Value | This determines whether you want to debug information to be outputted as the game starts. For workshop releases, please make sure this is set to false. This setting is purely for assisted debugging while in development. |

### Dependencies
| Field | Value |
| --- | --- |
| Key | Dependencies |
| Type | <String, SemVersion> |
| Required | True |
| Default | {} |
| Value | This describes your mod's dependencies. If the dependencies are not met, then your mod will not be loaded and an error will be logged. |

# Shared Properties
These properties are shared by all game data objects.

### Type
| Field | Value |
| --- | --- |
| Key | Type |
| Type | String |
| Required | True |
| Value | Item <br> ItemGroup <br> Dish |

### ModificationType
| Field | Value |
| --- | --- |
| Key | ModificationType |
| Type | String |
| Required | True |
| Value | NewGDO |

### UniqueNameID
| Field | Value |
| --- | --- |
| Key | UniqueNameID |
| Type | String |
| Required | True |
| Value | This is the unique name of your game data object. (Unique within your mod) |

### GDOName
| Field | Value |
| --- | --- |
| Key | GDOName |
| Type | String |
| Required | False |
| Default | "" |
| Value | This is the internal name of your game data object. I have no idea whats its useful for but it exists. |

### BaseGameDataObjectID
| Field | Value |
| --- | --- |
| Key | BaseGameDataObjectID |
| Type | int |
| Required | false |
| Default | -1 |
| Value | If -1, this property is ignored. Otherwise, KitchenLib attempts to use the item with the given ID to patch this item. |

# Item
An Item describes a singular item.

### Properties
| Field | Value |
| --- | --- |
| Key | Properties |
| Type | [ItemProperty] |
| Required | False |
| Default | [] |
| Value | Properties are components defined by PlateUp to give your game data objects unique properties. More info can be found [here]() |

### Materials
| Field | Value |
| --- | --- |
| Key | Materials |
| Type | [Material] |
| Required | False |
| Default | [] |
| Value | Materials describe how your prefab's components appear visually. Custom Materials can be created by pressing ``` ctrl alt t```. |

### Prefab
| Field | Value |
| --- | --- |
| Key | Prefab |
| Type | String |
| Required | False |
| Default | null |
| Value | If the value is an integer, it will be interpreted as an ID and the prefab of the game data object with the given ID will be used. If the value is an integer, then the asset will be interpreted as the path of the prefab within your AssetBundle. If this value is null and SidePrefab is provided, then Prefab is set equal to the value of SidePrefab because it is assumed your Item describes a side. If both values are null, then an Error Prefab will be used as a placeholder asset. |

### SidePrefab
| Field | Value |
| --- | --- |
| Key | SidePrefab |
| Type | String |
| Required | False |
| Default | null |
| Value | If the value is an integer, it will be interpreted as an ID and the prefab of the game data object with the given ID will be used. If the value is an integer, then the asset will be interpreted as the path of the prefab within your AssetBundle. If this value is null, then an Error SidePrefab will be used as a placeholder asset. |

### Processes
| Field | Value |
| --- | --- |
| Key | Processes |
| Type | [ItemProcess] |
| Required | False |
| Default | [] |
| Value | Processes describes the ItemProcesses that this Item can undergo. |

### DirtiesTo
| Field | Value |
| --- | --- |
| Key | DirtiesTo |
| Type | Item |
| Required | False |
| Default | null |
| Value | This is the result Item provided once a customer has finished eating. |

### MayRequestExtraItems
| Field | Value |
| --- | --- |
| Key | MayRequestExtraItems |
| Type | [Item] |
| Required | False |
| Default | [] |
| Value | No clue, don't touch this I guess. |

### SplitSubItem
| Field | Value |
| --- | --- |
| Key | SplitSubItem |
| Type | Item |
| Required | False |
| Default | null |
| Value | This is what this Item can split to. |

### SplitDepletedItems
| Field | Value |
| --- | --- |
| Key | SplitDepletedItems |
| Type | [Item] |
| Required | False |
| Default | [] |
| Value | These are the Items left after you've split all the Items out. |

### SplitByComponentsHolder
| Field | Value |
| --- | --- |
| Key | SplitByComponentsHolder |
| Type | Item |
| Required | false |
| Default | null |
| Value | No clue, don't touch this I guess. |

### RefuseSplitWith
| Field | Value |
| --- | --- |
| Key | RefuseSplitWith |
| Type | Item |
| Required | false |
| Default | null |
| Value | No clue, don't touch this I guess. |

### DisposesTo
| Field | Value |
| --- | --- |
| Key | DisposesTo |
| Type | Item |
| Required | false |
| Default | null |
| Value | This is the result Item provided when used on a bin. |

### DedicatedProvider
| Field | Value |
| --- | --- |
| Key | DedicatedProvider |
| Type | Appliance |
| Required | false |
| Default | null |
| Value | This is the Appliance used to provide this Item. |

### ExtendedDirtItem
| Field | Value |
| --- | --- |
| Key | ExtendedDirtItem |
| Type | Item |
| Required | false |
| Default | null |
| Value | No clue, don't touch this I guess. |

### ExtraTimeGranted
| Field | Value |
| --- | --- |
| Key | ExtraTimeGranted |
| Type | float |
| Required | false |
| Default | 0.0 |
| Value | This is how much extra time is provided when a customer asks for this Item. |

### ItemValue
| Field | Value |
| --- | --- |
| Key | ItemValue |
| Type | String |
| Required | false |
| Default | Small |
| Value | Sets the Reward. <br> None -> 0 <br> SideSmall -> 1 <br> SideMedium -> 2 <br> SideLarge -> 3<br> Small -> 3<br>Medium -> 5<br>MediumLarge -> 6<br>Large -> 8<br>ExtraLarge -> 10 |

### MaxOrderSharers
| Field | Value |
| --- | --- |
| Key | MaxOrderSharers |
| Type | int |
| Required | false |
| Default | 0 |
| Value | This is how many customers this Item will serve. |

### SplitCount
| Field | Value |
| --- | --- |
| Key | SplitCount |
| Type | int |
| Required | false |
| Default | 0 |
| Value | This is how many times this Item can be split. |

### SplitSpeed
| Field | Value |
| --- | --- |
| Key | SplitSpeed |
| Type | float |
| Required | false |
| Default | 1.0 |
| Value | This is how fast you can split this Item. |

### AllowSplitMerging
| Field | Value |
| --- | --- |
| Key | AllowSplitMerging |
| Type | boolean |
| Required | false |
| Default | false |
| Value | When TRUE : SplitSubItem can be returned back to this Item. |

### PreventExplicitSplit
| Field | Value |
| --- | --- |
| Key | PreventExplicitSplit |
| Type | boolean |
| Required | false |
| Default | false |
| Value | No clue, don't touch this I guess. |

### SplitByComponents
| Field | Value |
| --- | --- |
| Key | SplitByComponents |
| Type | boolean |
| Required | false |
| Default | false |
| Value | When TRUE : This Item will split based on the components in the ItemGroup (Only works for ItemGroups) |

### SplitByCopying
| Field | Value |
| --- | --- |
| Key | SplitByCopying |
| Type | boolean |
| Required | false |
| Default | false |
| Value | No clue, don't touch this I guess. |

### IsIndisposable
| Field | Value |
| --- | --- |
| Key | IsIndisposable |
| Type | boolean |
| Required | false |
| Default | false |
| Value | When TRUE : This Item can't be used on a bin. |

### ItemCategory
| Field | Value |
| --- | --- |
| Key | ItemCategory |
| Type | String |
| Required | false |
| Default | Generic |
| Value | Generic <br> Crates <br> Documents <br> MenuChoice <br> LayoutChoice <br> ProviderOnly <br> Plant <br> Contract <br> NonLoadoutCrate <br> Honestly have no clue what the point of this value is.|

### ItemStorageFlags
| Field | Value |
| --- | --- |
| Key | ItemStorageFlags |
| Type | String |
| Required | false |
| Default | None |
| Value | None <br> Small <br> StackableFood <br> OutsideRubbish <br> Dish <br> No idea, use your own discretion |

### HoldPose
| Field | Value |
| --- | --- |
| Key | HoldPose |
| Type | String |
| Required | false |
| Default | Generic |
| Value | Generic <br> Mop <br> Hand <br> NoPose <br> How players hold the item, use your own discretion for which one to use |

### IsMergeableSide
| Field | Value |
| --- | --- |
| Key | IsMergeableSide |
| Type | bool |
| Required | false |
| Default | false |
| Value | When TRUE : this Item can be merged as a side to an ItemGroup. |

### ColourBlindTag
| Field | Value |
| --- | --- |
| Key | ColourBlindTag |
| Type | String |
| Required | false |
| Default | null |
| Value | The colour blind tag for the item. |

### RewardOverride
| Field | Value |
| --- | --- |
| Key | RewardOverride |
| Type | int |
| Required | false |
| Default | -1 |
| Value | If -1, then no override is applied. Else, the Reward for the item is changed according to the value of this property. |

# ItemGroup
ItemGroups inherits all properties of Items. In addition to those properties, ItemGroups have some additional properties listed below.

### Sets
| Field | Value |
| --- | --- |
| Key | Sets |
| Type | [ItemSet] |
| Required | false |
| Default | [] |
| Value | These are the Items required to be merged to complete this ItemGroup. |

### CanContainSide
| Field | Value |
| --- | --- |
| Key | CanContainSide |
| Type | boolean |
| Required | false |
| Default | false |
| Value | When TRUE : Sides can be merged with this ItemGroup. |

### ApplyProcessesToComponents
| Field | Value |
| --- | --- |
| Key | ApplyProcessesToComponents |
| Type | boolean |
| Required | false |
| Default | false |
| Value | When TRUE : Processes applied to this ItemGroup will also apply to all active Components |

### AutoCollapsing
| Field | Value |
| --- | --- |
| Key | AutoCollapsing |
| Type | boolean |
| Required | false |
| Default | false |
| Value | When TRUE : This ItemGroup will be treated as a regular Item |

### AutoSetupItemGroupView
| Field | Value |
| --- | --- |
| Key | AutoSetupItemGroupView |
| Type | boolean |
| Required | false |
| Default | true |
| Value | When True : This ItemGroup's view will be setup automatically. |

### Labels
| Field | Value |
| --- | --- |
| Key | Labels |
| Type | [ColourBlindLabel] |
| Required | false |
| Default | [] |
| Value | The colour blind labels for the Itemgroup. |

# Dish

# Internal Properties
Don't override these unless you are sure of what you are doing.

### ModID
| Field | Value |
| --- | --- |
| Key | ModID |
| Type | String |
| Required | false |
| Default | {Author}.{ModName} |
| Value | This is autogenerated from {Author}.{ModName}. |

### GameDataObject
| Field | Value |
| --- | --- |
| Key | GameDataObject |
| Type | GameDataObject |
| Required | false |
| Default | GameDataObject |
| Value | This object is used internally to translate between KitchenLib and PlateUp. |

### Reward
| Field | Value |
| --- | --- |
| Key | Reward |
| Type | int |
| Required | false |
| Default | 1 |
| Value | Ignore this property and use ItemValue instead. |

### ID
| Field | Value |
| --- | --- |
| Key | ID |
| Type | int |
| Required | false |
| Default | {ModID}:{UniqueNameID} |
| Value | This is used internally to identify this item. |

### LegacyID
| Field | Value |
| --- | --- |
| Key | LegacyID |
| Type | int |
| Required | false |
| Default | {ModName}:{UniqueNameID} |
| Value | This is used internally to identify this item. |