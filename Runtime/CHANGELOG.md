# '2.6.4' - Hotfix 2 Electric Boogaloo
* Fixed an NRE on ``DestroyModel`` when a custom item tier was added using MSU's systems and a pickup didn't run ``RebuildModel`` beforehand.
* Fixed custom item tier VFX not properly clearing on the associated pickup changing and added a check to ensure the ItemIndex was valid prior to creating the VFX.
* Fixen an NRE when InteractableDCCS was null on a stage

# '2.6.3' - Hotfix

* Fixed an issue where sometimes cards added by the ``MonsterCardProvider``and the ``InteractableCardProvider`` would create cateogires with weight 0 under specific circumstances.
* 3.0.0 is still planned to be the next major version.

# '2.6.2' - Beginning of the End

* This is a **Transitory Release** for MSU, unless a new patch is released, the next big version will be MSU 3.0.0
  * MSU comes bundled with the StubbedShaders from Risk of Thunder, however, for a long time, there have been duplicate stubbed shaders in the mod. This issue is rectified in 3.0.0 and since its a breaking change it'll result on a new major version.
  * It is extremely recommended to use this version to _migrate from deprecated solutions_ to new solutions, as deprecated solutions will be **deleted** on 3.0.0; This includes:
    * ``ParallelMultiStartCoroutine`` -> ``ParallelCoroutine``
    * ``ContentUtil.PopulateTypeFields`` -> ``ContentLoadHelper.PopulateTypefields``
    * ``MSU.CoroutineWithResult`` -> ``HG.Coroutines.CoroutineWithResult``
    * ``LoadingScreenSpriteUtility`` -> Interaction with ``LoadingScreenFix`` directly
    * ``GenericRendererInfoContainer`` -> ``CustomGameObjectActivationInfoContainer``
    * ``InteractableModule.moonstormInteractables`` will become a ``ReadOnlyDictionary<NetworkIdentity, IInteractableContentPiece>`` dictionary
    * ``ExtendedEliteDef.VanillaTier`` -> ``ExtendedEliteDef.VanillaEliteTierEntry``
    * ``ItemDisplayDictionary`` -> ``ItemDisplayAddressedDictionary``
    * ``NamedItemDisplayRuleSet`` -> ``ItemDisplayRuleSet```
    * ``VanillaSkinDef`` -> ``UberSkinDef``
* All scriptable objects have migration tools to make the process less of a hassle
* The Legacy (MSU 1.0.0) code will be _removed_ from the github repository as well.
* Thanks for your continued support

## Runtime

* Fixed False Son and Alloy Hunter having no animations
* Deprecated ``GenericRendererInfoContainer``, replaced by the base game ``CustomGameObjectActivationInfoContainer``
* Fixed MSU not registering Entity States to the game
* MSU's ParallelCoroutine is no longer deprecated
    * This version is still accurate to ``HG.Coroutines.ParallelCoroutine``, however, it has built in pooling functionality
    * It is recommended to use MSU's Parallel Coroutine as oposed to ``HG.Coroutines.ParallelCoroutine``
* ``TransformPathAttribute`` can now specify a component type requirement rather than getting it from a sibling property
* ``CoroutineWithResult`` and it's child class has been deprecated, replaced by the base game ``HG.Coroutines.CoroutineWithResult``
* Fixed an NRE during ItemTier custom model destruction

## Editor

* Added a ``MaterialEditorFixer`` editor ScriptableObject, which is used to fix Stubbed Shader materials from MSU 2.0 to MSU 3.0
* Fixed situations where the ``TransformPathAttributePropertyDrawer`` would fail to draw properties properly

# '2.6.1' - IDAD

## Runtime

* Added KeyItemDef to the list of acceptable ScriptableObject to the ``ItemDisplayAddressedDictionary`` 

## Editor

* Updated to utilize RoR2EditorKit version 6.0.0 or greater

# '2.6.0' - Hallowed Concepts

## Runtime

* Updated to Hallowed Concepts (1.5.0)
* The mod no longer ships with the PDB file.
* Added the following types to support KeyItems:
    * KeyItemModule
    * IKeyItemContentPiece
* Interactable Module now supports Interactables that don't implement ``IInteractable`` interface.
    * This fixes #86
        * Developer Note: This was done under the assumption that all interactables implement the interface, this is not the case for with Trishops which _spawns_ the interactables and itself doesnt have the interface. To remedy this the ``ReadOnlyDictionary<IInteractable, IInteractableContentPiece>`` dictionary has been replaced by a ``ReadOnlyDictionary<NetworkIdentity, IInteractableContentPiece>``, as all interactables _do need_ a Network Identity.
        * Old dictionary will still be populated, but it'll miss any interactables that lack the ``IInteractable`` interface.
* Added the ``InitializationExceptionWatcher`` class.
    * When a mod throws an exception during initialization, instead of locking the game the game will continue loading and register the exception.
    * When the main menu appears, a dialog box is shown, warning the user about the exceptions and the potential instability of the game.
    * All modules in MSU support this new feature, the feature is public and has different ways to be accessed.
    * Fixes (#84)
* Added proper dictionary checking to MSUContentManagement (Fixes #83)
* Added null checks to the addition of Monsters in the CharacterModule class (Fixes #85) 
* Deprecated ``ContentUtil.PopulateTypeFields`` methods, they now redirect to ``ContentLoadHelper.PopulateTypeFields()`` instead, as the base game method now matches MSU's utility.
* Exposed the private method ``ContentUtil.HandleAssetAddition`` with the method ``ContentUtil.AddAssetToContentPack()``. (Fixes #81)

## Editor

* Added a new field to ``ChangeAssemblyBuildMode`` to allow changing wether Debug Databases are staged or not.

# '2.5.1' - ItemDisplay Hotfix

## Runtime

* Deprecated ItemDisplay solution (``NamedItemDisplayRuleSet`` and ``ItemDisplayDictionary``) now regenerate the IDRS's runtime values in an async fashion.
* Removed ``CreateAssetMenuAttribute`` from ``NamedItemDisplayRuleSet``
* Added clarification to ``UberSkinDef`` that it does not append to the TargetObject's modelSkinController.
* Fixed ``ItemModule``and ``SceneModule``processing ``IAsyncContentInitializer`` interfaces incorrectly.
* DEBUG only:
    * Fixed ItemDisplayHelper accidentally setting all rules with a valid child locator entry name to the first child locator entry name.
    
# '2.5.0' - ItemDisplay Replacement

## Runtime

* Removed the ``ExtendedEliteDef.VanillaTierFlags`` enum from ``ExtendedEliteDef``
    * Note from Nebby: The VanillaTierFlags system was flawed as it did not make sense for it to be a flags enum. Since MSU adoption is still relatively small, i went ahead and checked if Starstorm2 utilized the feature. Since SS2 didn't use it, i went ahead and replaced it with a new Enum for elite tiers.
* Added ``ExtendedEliteDef.VanillaEliteTierEntry``, which is used to reference the vanilla tiers of elites.
    * Unlike ``VanillaTier``, the Tier1 and Tier1.5 are separate enum entries, the concept of ``HonorDisabled``and ``HonorActive`` (which are used to reference both Tier1 and Tier1.5) have been replaced by ``GlobalTier1`` and ``GlobalTier1Honor`` respectively.
* UberSkinDef now utilizes ``AddressableComponentRequirementAttribute`` and ``NoCatalogLoadAttribute``, to ensure proper prefab selection and no BaseSkins loaded from the catalog.
* Added the ``ItemDisplayAddressedDictionary``
    * Replaces the ItemDisplayDictionary
    * An ``ItemDisplayAddressedDictionary`` is utilized for adding new item display rules to multiple ``Vanilla Exclusive`` ItemDisplayRuleSets
    * Display Prefab selection can be referenced via addresses, this was done to allow for new spike placements for Mithrix.
    * Has a ContextMenu utilized to populate with vanilla references, utilizing the key asset's metadata as a template.
    * Each ``ItemDisplayAddressedDictionary`` needs to be initialized using ``AddEntries()`` for the new entries to appear.
* Deprecated ``ItemDisplayDictionary`` and ``NamedItemDisplayRuleSet``
    * Note from Nebby: The memop update allowed the modding community to reference both Key Assets and Display Prefabs utilizing addressables, this in turn made the NamedItemDisplayRuleSet's main goal (serializing an IDRS at editor time) obsolete. The ItemDisplayDictionary was replaced with the ``ItemDisplayAddressedDictionary`` as a result. Both have a new wizard for upgrading to IDRS and IDAD respectively.
* Improved the robustness of ILHooks in the API (Thanks MysticalChicken!)
* Added a ``CoroutineWithResult`` Coroutine, which as it's name suggests, is a coroutine that eventually returns a value.
* Added a new ContentPiece-addon interface, the ``IAsyncContentInitializer``
    * The ``AsyncContentInitializer`` interface, as the name suggests, is used to initialize content in an asynchronous fashion.
    * This can be utilized for example, to run ``UberSkinDef.PreBake()`` method on a ``VanillaSurvivorContentPiece`` to intialize the UberSkinDef. Or run ``ItemDisplayAddressedDictionary.AddEntries()`` on a ``ItemContentPiece`` to add said item's displays.

## Editor

* Fixed TransformPathDropdowns having a weird formatting for the "this" option
* Removed old UberSkinDef related editor classes
* EntityStateTypeCollection now has a ``Add Scripts found on this Directory and Children`` context menu.
* Removed a large amount of classes related to ``ItemDisplayDictionary``, ``NamedItemDisplayRuleSet``and ``VanillaSkinDef``

# '2.4.3' - Bugfixes

* Thanks @MysticalChicken for the fixes regarding content addition of DroneDefs and CraftableDefs!

## Runtime

* ConfiguredVariable's configHash is now calculated using ``HashCode.Combine``
* Added ability to Disable a drone in ``ContentUtil.cs``
* ``ContentUtil.HandleAssetAddition`` now properly handles ``DroneDef`` and ``CraftableDef``
* Fixed an issue with ProperSave where language loading could cause exceptions at runtime

## Editor

* Updated RoR2EditorKit dependency to at least 5.6.0

# '2.4.2' - I'm tired man

* Updated because github version was pointing to the wrong commit hash :D
* Erros will be fixed on 2.4.3 as a result.

# '2.4.1' - Alloyed Peaklective

* Updated to Alloyed Collective (1.4.0)
* Note: This is being released in this state due to the maintainer going on vacation for thanksgiving week, any errors will be fixed on 2.4.2

## Runtime

* Added the UberSkinDef, the all in one skin solution for both regular and vanilla characters
  * Contains support for creating skins for both Vanilla characters and Custom characters utilizing the rootTransform field
  * Has built-in support for R2API.Skin's SkinVFXInfo
  * Meant to replace VanillaSkinDef
* Added a SerializableStaticMethod, which can be utilized to Serialize a Static Method... duh
  * Specify arguments utilizing the RequiredArguments attribute
  * Decorate a method with the MethodDetector attribute so it can be detected by the editor scripts
* Added a TransformPathAttribute, which can be utilize to serialize a transform path into a string field
  * Specify the name of a property in the SerializedObject which contains teh reference to the root object itself.
  * Supports GameObjects, AssetReferenceT<GameObject> and AddressReferencedPrefab
* AddressReferencedSkinDef can now specify wether it can load a skin via the Catalog
* Fixed a bug where buff behaviours could modify state prior to being added to the internal dictionary


## Editor
* Fix the AddressReferencedSkinDefDrawer checking for a nonexistent define
* Added a SkinDefMigrationWizard... which doesnt work :D

# '2.3.2' - Improvements

## Runtime

* Added ``TargetAssetNameAttribute``support to ``ContentUtil.PopulateTypeFields()``
    * Thanks MysticalChicken 🐤
* ``ContentUtil.PopulateTypeFields`` now has a prefered Overload that includes the base game ``Func<string, string> fieldNameToAssetNameConverter``
* Updated the ExtendedEliteDef to support adding to multiple, or singular elite tiers from the base game.
    * This is because ExtendedEliteDef only allowed you to add to both 1 and 1.5 tiers, instead of exclusively tier 1.5, making "1.5" elites more difficult to add than necesary.
    * Fixes [#74](https://github.com/TeamMoonstorm/MoonstormSharedUtils/issues/74) as a result

# '2.3.1' - Interactables

## Runtime

* Fix interactable module failing to add interactables

# '2.3.0' - Memory Optimization

* Updated to 1.3.9 (Memopt)

## Runtime

* Marked vanilla skin defs as deprecated.
    * Stubbed the methods as a result.
    * System will be replaced by a new one utilizing SkinDefParams.
* The CharacterModule will now ensure that a survivor's DisplayPrefab and BodyPrefab have the same skins array.

# '2.2.3' - False Son if it was a fun boss

## Runtime

* Updated to BalancePatch2
* Character and Interactable module now only add their Cards to the always available standard category rather than all categories
    * This was done to accomodate the new "DCCS Blender" system
* Fixed the Prerequisite achievment system of AchievableUnlockableDef not working properly
    * This however breaks achievement collection... oops, we recommend using realer cheat unlocks to re-unlock everything
* Fixed the EquipmentCatalog adding elites to the wrong tiers
* Fix ItemTierPickupDisplayHelper spawning the displays at position 0 and unparented
* ItemTierModule should now properly assign the ItemTierDef's darkColorIndex to the correct value

## Legacy Runtime

* The legacy runtime assembly now only enables if the game has been imported

## 

# '2.2.2' - Loading Screen Sprite Changes

## Runtime

* Added dependency to ``LoadingScreenSpriteFix``
* Marked the ``LoadingScreenSpriteUtility`` class as obsolete
    * Using the LoadingScreenSpriteFix's API is encouraged instead of using this class
    * Methods now just call the LoadingScreenSpriteFix methods to avoid backwards compat breaking

# '2.2.1' - Hotfix

## Runtime

* Fixed an oversight which caused the ``BaseMasterItemBehaviour`` system to always be disabled.

# '2.2.0' - Material Variants

## Runtime:

* Added the ``MaterialVariant`` system
    * A MaterialVariant is a custom ``ScriptableObject`` that allows you to create a Variant of an existing material.
    * By supplying an original material, you're able to override specific shader properties of said material.
    * Works with both regular shaders and the ``AddressableMaterialShader`` system
* Added new features to ``ExtendedEliteDef``
    * ``ExtendedEliteDef`` can now replace the light color of CharacterBodies.
    * ``ExtendedEliteDef`` can now specify a material override for particle system renderers in a CharacterBody
* Most modules will no longer apply hooks when there's no content ingame utilizing said modules.
* Added a new method for adding a standalone ``SimpleSpriteAnimation`` in ``LoadingScreenSpriteUtility``
    * The ``SimpleSpriteAnimation`` will get destroyed when the loading screen is over.
* Marked ``ParallelMultiStartCoroutine`` as Obsolete.
    * All usages of ``ParallelMultiStartCoroutine`` have been replaced by ``ParallelCoroutine``


## Editor:

* The ``ShaderDictionary`` system now exists in the main assembly alongside other shader related qualities
    * This is due to the new ``MaterialVariant`` system

## Legacy:

* Marked all classes and structs as ``[Obsolete]``

# '2.1.0' - Fixes and Async Additions

## Runtime:

* Adjusted the ``ShaderUtil`` class to also copy over the render queue for addressable material shaders
* Addressable Material Shaders now work properly in the editor again
* Removed accidental ``[Obsolete]`` attributes from ItemModule
* Fixed an issue where the ``MSUEliteBehaviour`` would spawn multiple effect prefabs.
* Fixed an issue where the ``MSUEliteBehaviour`` would not destroy itself when the ``MSUContentManager`` behaviour was destroyed, causing effects to linger on
* Fixed an issue where the ``FormatToken`` attribute wouldnt properly retrieve the corrent formatting value.
* Fixed an Issue where ``ConfiguredVariable.configFileIdentifier`` was being treated as ReadOnly *Before* the config was bound.
* Added log methods when an end user attempts to change a now read only property of a ``ConfiguredVariable``
* Added an instance property to ``MSUMain``
* Added a boolean property to the ``ConfigSystem``to check if the Configuration systems have been bound
* Fixed various issues with the ``LoadingScreenSpriteUtility``
* Changed around how language is loaded.
    * LanguageFiles are now loaded by the ``LanguageFileLoader``
    * Loading can either be synchronous or asynchronous.
    * Language tokens are added directly to the currently loaded language.
        * This fixes an issue where MSU would wrongfully unload the english language, causing issues with other mods.

## Legacy:

* Removed all the classes that do not inherit from ``UnityEngine.Object``.
* All the classes and structs left have been marked as ``Obsolete``.

# '2.0.0' - Seekers of the API

## General

* Updated to version ``1.3.Z`` of the Game, otherwise known as the Seekers of the Storm release.
* Updated to version ``2021.3.33`` of Unity.
* A Complete ground up rewrite of the API, Moonstorm Shared Utils version 2.0 is the most stable and performant version created yet.
* While there have been hundreds, if not thousands of changes below the hood, you can look below for the main changes MSU 2.0 brings.

## Runtime

### Major Changes:

* Asset loading is now completely asynchronous, utilization of the ``IContentPackProvider`` system and understanding of ``Coroutines`` is heavily encouraged for initializing your content.
* Most of the API marked as obsolete has been removed.
* Classes have been changed their names to better reflect what they do (``TokenModifier`` has been renamed to ``FormatToken``)
* The old API, now called "MoonstormSharedUtils.Legacy" internally, is still included in the GithubRepo, this was done to allow a "smooth" switch between both versions of the API
    * The LegacyAPI will be removed in a future version, and does not work ingame, it exists purely to ensure no references in unity are lost.

#### "Loader" classes have been removed completely.

* ``Loader`` classes such as ``AssetLoader``, ``ConfigLoader``, ``LanguageLoader`` and others where confusing to utilize and obfuscated too much code of what was going on behind the scenes.
    * We recommend utilizing the ``MSUTemplate`` github repo (coming soon) to create new mods utilizing MSU, the Template already comes with prebuilt static classes that handle Assets, Configs, Logging and ``IContentPackProvider`` classes that replace the now defunct "Loader" classes.
    * For language loading, you can now use the ``LanguageFileLoader`` class.
    * Most of the methods relating to the ConfigurationSystem has been consolidated into the ``ConfigFactory`` class.

#### Modules and Content Classes have changed drasticly

* Modules are no longer instantiable and are now static.
    * This has been done to avoid the confusing system of "inheriting" from a module to utilize it's functionality.
    * For curated process of content initialized and added to the game, you can utilize the ``IContentProvider`` system from the API.

* ContentBase classes and it's subclasses have been replaced.
    * This system was replaced by the IContentPiece system. a "Content Piece" is any type of Asset or Object that adds new features to the game.
    * Loading of assets on the constructor level is now discouraged, as ``IContentPiece``contains a coroutine method that'll be called by its module to load it's asset asynchronously in parallel.
    * ``IContentPiece``s still rely on modules for initialization. To initialize your mod's content you can utilize it's respective module's ``Initialize`` method, which works as a coroutine that you can await in your ContentPackProvider.

* Added the IContentPieceProvider system.
    * A ContentPieceProvider, like its name says, provides IContentPiece instances to a MSU Module.
    * You can either create the provider manually, or utilize the methods inside ``ContentUtil`` to automatically scan and create a provider for your content.

* The following modules and content classes have been removed:
    * ``EliteModuleBase`` && ``EliteBase``
        * The functionality of the module has been assigned to the ``EquipmentModule``, while now you can use the ``IEliteContentPiece`` to create elite equipments.
    * ``BuffModuleBase`` && ``BuffBase``
        * Buff overlays have been assigned to a new class called the ``BuffOverlays`` class.
    * ``DamageTypeModuleBase`` && ``DamageTypeBase``
    * ``ProjectileModuleBase`` && ``ProjectileBase``
    * ``UnlockablesModuleBase`` && ``UnlockableBase``
    * The removed classes with no alternatives have been removed because the type of "Content" they managed cannot exist "by themselves". For example, a "DamageType" does not exist on its own, it's always related to a proper content piece such as a Character.

#### Events have been reworked completely.

* The ``EventDirector`` system, while it had good intentions, it proved to be difficult to work with and not scalable for bigger projects, as such, the Event system has been replaced by the ``GameplayEvent`` system.
    * ``GameplayEvent``s are custom GameObjects that change how the game's played in a temporary fashion, the mod ``Starstorm2`` showcases what's possible with this framework. Events being GameObjects means you can properly utilize the Component framework that unity provides.
    * ``GameplayEvent`` are no longer spawned automatically by MSU, instead, the mod author must utilize the ``GameplayEventManager`` for spawning new events according to their desired functionality.
    * The ``GameplayEvent`` system also has the ``GameplayEventRequirement`` component, a component that can be inherited to specify custom requirements for a ``GameplayEvent`` to be spawned succesfully using the ``GameplayEventManager``.
    * The EventText system has been rewritten, and now no longer overlaps texts and supports more features.
    * EntityState based events are still supported, as ``GameplayEvents`` are NetworkBehaviours and as such can utilize the EntityStateMachine system.

#### Buff Behaviours are no longer Ephemeral.

* While the BuffBehaviour system allowed modders to create complex monobehaviours when buffs where applied, it had the fatal flaw of Buffs not being something "constant" for a body (they can be timed). This in turn caused issues related to GarbageCollection and FrameDrops for potentially constant creation and destruction of Components.
    * To remedy this, BuffBehaviours are now static and will never be removed from the body, instead, the behaviours will be dynamically enabled and disabled depending on the amount of buffs the body has.

# '1.6.2' - Whoops

## Runtime

* Removed "Error On Obsolete" setting for MSDirectorCardCategorySeleection and MSDCCSPool

## Editor

* Fixed Inspectors still showing the deprecated fields instead of the new ones

# '1.6.1' - Dependency changes and Rectifications

* Added Onboarding and Documentation to begin developping a PR for MSU, Thanks Buns!

## Runtime:

* Now Dependant on ``R2API_Addressables``
* Deprecated the following classes:
    * ``AddressableAsset``
    * ``AddressableBuffDef``
    * ``AddressableEliteDef``
    * ``AddressableEquipmentDef``
    * ``AddressableExpansionDef``
    * ``AddressableGameObject``
    * ``AddressableItemDef``
    * ``AddressableSpawnCard``
    * ``AddressableUnlockableDef``
        * These have been replaced by the AddressReferencedAsset system from ``R2API_Addressables``
        * Any ScriptableObject affected by these changes now have a ContextMenu for upgrading to their new versions.
    * ``MSDCCSPool``
    * ``MSDirectorCardCategorySelection``
        * These have been replaced by the ``AddressableDCCSPool`` and ``AddressableDirectorCardCategorySelection`` from ``R2API_Director``
* ``InteractableBase`` and ``MonsterBase`` can now specify multiple Cards.
* ``InteractableBase`` and ``MonsterBase`` can now implement custom IsAvailable methods, which will determine if the Monster or Interactable will be added to the stage
* Added ``IEqualityComparers`` for ``MSMonsterDirectorCard`` and ``MSInteractableDirectorCard``, used for comparing equality between card prefabs.
* ``AddressableInjector`` now only shows fields which are of type ``UnityEngine.Object``, largely cutting the amount of invalid options
* Fixed issues where ``AddressableInjector``, ``CameraInstantiator``, ``InstantiateAddressablePrefab`` and ``SurfaceDefInjector`` would cause invalid GUIDs on scenes
* Attempted to fix an issue where MSU would create multiple reflection type objects during dependent mod initializations
* Fixed issue where the EventDirector would sometimes fail to find the required state machine

## Debug Build Exclusive

* MSU now only breaks when a fatal log is reached.

## Editor

* Removed property drawers for AddressableAsset related classes.

# '1.6.0' - LogLoader and Utilities

* Reformatted the Readme

## Runtime:

* Modified the ``EventDirector`` scaling system to no longer be exponential.
    * New scaling formula is ``PlayerTeamLevel * (currentStageCount / 5) * DifficultyScalingValue``
* Fixed issue where CharacterBase classes wouldnt be added to the CharacterModule's Dictioanries.
* Added ``LogLoader``, a Logging system for mods
    * Based off the ``MSULog`` class
    * Uses the ``BepInEx`` ``ManualLogSource``
    * Contains static methods for logging level ``Info``, ``Message``, ``Debug``, ``Warning``, ``Error``, ``Fatal``
    * On the ``UnityEditor``, these static methods use the ``UnityEngine.Debug`` class' methods to avoid exceptions
* ConfigFiles created with ``ConfigLoader`` can now specify if they show as separate entries in the RiskOfOptions ModSettings window
* Added missing support for ``KeyboardShortcuts`` on ``ConfigurableFieldAttribute``
* Added ``ConfigurableKeyBind``
* publicized the ``DelegateContainer``
    * With ``ConfigurableVariables``. Any methods that get invoked when the ``ConfigEntry`` changes are stored in a separate object, which allows ``ConfigurableVariables`` stored in temporary fields to be garbage collected.
    * A ``DelegateContainer`` stores these invoked methods, can be used to manually raise said methods.
* Deprecated ``ConfigurableString MakeConfigurableInt(string, Action<ConfigurableString>)`` as it was wrongly named.
    * Added a new method with the correct name to rectify this
* Fixed an issue where ``MSInteractableDirectorCard`` and ``MSMonsterDirectorCard`` couldn't specify the custom category's Weights. 

## Debug Build Exclusive:
* Removed the Material Tester. We recommend you use [this](https://thunderstore.io/package/Groove_Salad/RuntimeMaterialInspector/1.0.0/) instead
* ``LogLoader`` has a property to specify what level of severity of Debug.Log can cause a ``Debugger`` to ``Break``.
* Debugging related config entries for MSU are now stored on a separate ``ConfigFile``. The ``ConfigEntries`` in this ``ConfigFile`` also appears as a separate entry on RiskOfOptions's ModSettings window
* You can now toggle the ``Self Connect`` debugging feature
* Changed how Run-Start Command Invoking works.
    * Made each Command toggleable with a ConfigEntry
    * Added ability to automatically invoke the command ``god``
    * Added automatic invoke for command ``give_item extralife 100``
* Added Utility keybinds that can be triggered with key presses. The following commands are:
    * ``next_stage``
    * ``kill_all``
    * ``spawn_ai lemurian 1`` (parameters can be changed in a config entry)
    * ``teleport_on_cursor``
    * ``respawn``
    * ``remove_all_items``
    * ``noclip``
* Added a utility method on ``MSUtil`` to invoke commands

## Editor:
* Fixed general instability with the IDRS related inspectors and windows

# '1.5.5' - That was a lie

* Fixed issue with ConfigurableVariables
* ConfigLoader no longer throws null reference exceptions on Editor reload

# '1.5.4' - Config Update End

## Runtime:
* ``TokenModifierManager`` reformats tokens when the Risk of Options menu is closed
    * This in turn makes it so tokens are always updated with the proper values from configurations.
* ``TokenModifierAttribute`` now works with ``ConfigurableVariable`` classes
* ``TokenModifierAttribute`` can now have ``ModuloN`` stat type
* Non assigned ``ConfigurableVariables`` now get collected by the Garbage Collector, while keeping any of their ``OnConfigured`` actions in memory
* Added a ``ConfigEntryBase`` property to ``ConfigurableVariable``
* Added a ``ConfigHash`` property to ``ConfigurableVariable``
* ``OnConfigChanged`` event in ``ConfigurableVariable`` now becomes ReadOnly once its configured
* Increased verbosity of ``ToString()``method of ``ConfigurableVariable``
* Deprecated ``SetOnConfigChanged(OnConfigChangedDelegate)`` on the following ConfigurableVariables
    * ConfigurableString
    * ConfigurableInt
    * ConfigurableFloat
    * ConfigurableEnum
    * ConfigurableColor
    * ConfigurableBool
    * (These have been replaced by ``AddOnConfigChanged(OnConfigChangedDelegate)`` to ensure method chaining works properly.)
* Made all of the dictionary that have string keys to be case insensitive

# '1.5.3' - That was stupid

## Runtime:
* Constructor for ConfigurableVariable no longer attempts to set the ``ModGUID`` and ``ModName`` to the Calling Assembly's ``BaseUnityPlugin``
* Added Factory methods to ``ConfigLoader<T>`` to create ConfigurableVariables and their built in inheriting classes.
    * Factory methods require an instance of your ConfigLoader to work
    * Factory methods automatically set the ConfigurableVariable's ``ModGUID`` and ``ModName``
    * Factory methods contain an optional ``Action<ConfigurableVariableType>`` to initialize the configurable variable, as a near identical implementation of initializing them using the ``ObjectInitializer`` pattern

# '1.5.2' - ConfigurableVariable improvements

## Runtime:
* Constructor for ``ConfigurableVariable`` attempts to automatically sets the ``ModGUID`` and ``ModName`` to the Calling Assembly's ``BaseUnityPlugin``
* Added a ``ToString()`` override to ``ConfigurableVariable<T>``

# '1.5.1' - De(eznuts)stroyImmediate

## Runtime:
* Fixed certain components and code using ``Object.DestroyImmediate()`` outside of an ``UnityEditor`` enviroment.

# '1.5.0' - Config Update May

* Now dependant on Risk of Options
* Cleaned up the source code

## Runtime:
* Deprecated ``TokenModifierAttribute.extraData``, replaced by ``operationData``
* Reworked the Configuration systems of MSU
* Deprecated ``ConfigurableFieldManager``, replaced by the ``ConfigSystem`` class.
* Deprecated ``ConfigLoader.identifierToConfigFile``
* Added ``OnConfigured`` method to the ``ConfigurableFieldAttribute``.
* Added ``RooConfigurableFieldAttribute``
    * Allows for very basic Risk of Options implementation.
    * Supports ``bool, float, int, string, UnityEngine.Color, Enum``
* Added ``ConfigurableVariable<T>`` class
    * Represents a variable that can be configured using the bepinex config system
    * Works as fields and properties.
    * a ``ConfigFile`` can be assigned directly or via the identifier system of the ``ConfigSystem``
    * Just like ``ConfigurableFieldAttribute``, if a ``Section`` and ``Key`` are not specified, it uses a nicified string of the ``DeclaringType`` and ``MemberInfo`` names
    * ConfigurableVariables can be created with method chaining or Object Initialization
    * ConfigurableVariables can be bound immediatly, or bound automatically when RoR2 loads
    * Doesnt support Risk of Options by itself
* Added the following classes that inherit from ``ConfigurableVariable``:
    1. ``ConfigurableBool``
    2. ``ConfigurableColor``
    3. ``ConfigurableEnum<TEnum>``
    4. ``ConfigurableFloat``
    5. ``ConfigurableInt``
    6. ``ConfigurableString``
    * These classes automatically gets implemented into your mod's RiskOfOptions configuration page.
    * Allows for complexity with the OptionConfig system of Risk of Options
* Implemented Risk of Options support for MSU's config

## Editor:
* Added ``InstallRiskOfOptions`` import extension`

# '1.4.3' - No one will ever know!

## Runtime:
* Added a Return statement on EventDirector's FindIdleStateMachine when the event card's event flags has the WeatherRelated flag.

# '1.4.2' - Fixes and Improvements

## Runtime:
* Fixed issue where instantiate addressable prefab wouldnt properly instantiate the prefab under multiplayer circumstances
* AddressableInjector, CameraInstantiator and SurfaceDefInjector now properly wont save the instantiated assets
* Fixed interactable and monster director cards not working properly
* Made the ``bool IsAvailable()`` method of Interactable and Monster director cards virtual
* Added new stubbed speed tree shaders
* Deprecated ``EventFlags.WeatherRelated``
* Event Cards can now specify the name of the entity state machine it must play on
* Added a method to the EventDirectorClass to add new EntityStateMachines.
* Fixed issue where the Event director wouldn't pick new cards after getting a valid one. causing repeating events without checking availability

## Debug Build Exclusive:
* Prefixed debug commands and convars with ``ms``
* Fixed the MoonstormIDH component not working properly
* Fixed MSUDebug having an unintended dependency on DebugToolkit
* Added back the EnableEvents conVar
* Added ``ms_enable_event_logging`` BoolConVar
* Added ``ms_play_event`` command, which tries to play an event while following the regular availability checks
* Added ``ms_add_credits`` command, which allows you to add or subtract credits from the Event Director.
    
## Editor:
* Fixed general issues with the NamedIDRS and ItemDisplayDictionary editor windows
* Removed InstallDebugToolkit import extension

# '1.4.1' - Whoops

* Fixed an NRE that could occur under specific circumstances caused by the ItemDisplayCatalog

# '1.4.0' - IDRS Utility and Stabilization

* Finally updated the ``package.json`` file to properly display the Runtime version

## Runtime:
* Objects loaded/instantiated by the AddressableComponents no longer save in editor and builds. theyre not editable but do show up in the hierarchy
* Fixed an issue where the ``ItemTierPickupDisplayHelper`` would throw an NRE under specific situations
* Added HOLY.dll support
    * Internally fixes issues where interfaces implementing ``IStatItemBehaviour.RecalculateStatsStart()`` would run after ``orig(self)``
* Added an ``AsValidOrNull`` extension method which allows the ussage of the ``?.`` and ``??`` operators with unity objects
* Improved the ``InstantiateAddressablePrefab`` (thanks Caxapexac)
* Marked ``AddressableKeyAsset`` and ``AddressableIDRS`` as Obsolete
* Marked ``NamedIDRS.AddressNamedRuleGroup.keyAsset`` and ``NamedIDRS.addressNamedDisplayRule.displayPrefab`` as Obsolete
* ``ItemDisplayDictionary`` can now have multiple display prefabs, the selected one is chosen via indices.
* Marked ``ItemDisplayDictionary.NamedDisplayDictionary.idrs`` and ``ItemDisplayDictionary.displayPrefabs`` as Obsolete
* Added ``ItemDisplayCatalog``
    * The ``ItemDisplayCatalog`` is used at Runtime for appending the item display data of ``ItemDisplayDictionary`` and ``NamedIDRS`` to their respective target
    * This is done via collecting all the IDRS in the game and assigning string keys, alongside collecting all the display prefabs, and assigning string keys that correspond to their key asset
    * In ``DEBUG`` mode, the ItemDisplayCatalog serializes all the data collected into an ``ItemDisplayCatalog.json``
    * The ``ItemDisplayCatalog.json`` is then used in the Editor for adding data and manipulating existing ``ItemDisplayDictionary`` and ``NamedIDRS`` assets
* Added ContextMenus for ``ItemDisplayDictionary`` and ``NamedIDRS`` for updating to the ``ItemDisplayCatalog`` system
    * This is also ran at runtime awake to ensure previous, non updated mods dont break.
* Fixed issue where moduleAvailability didnt work at all

## Editor:
* Updated to use RoR2EK 4.0.1
* Fixed issue where ``BasicBuild`` would Stage Assetbundles before Staging the Assembly
* Fixed issue where the ``GenericContributorBuild`` wouldn't have MSU in its whitelist
* Stubbed Shaders are now included in the MSU AssetBundle to avoid duplicate assets across multiple bundles
* ``CameraInstantiator`` now doesnt save in Editor (thanks Cacapexac)
* Added ``ItemDisplayCatalog`` class, which is populated by the ``ItemDisplayCatalog.json`` which is created at Run time when building MSU in Debug mode.
* Added a new and improved version of the NamedIDRS window that uses the ItemDisplayCatalog
* Added a new and improved version of the ItemDisplayDictionary window that uses ItemDisplayCatalog
* Fixed issue where ``DecaliciousDeferredDecal`` would have the wrong shader name

# '1.3.0' - Stage Creation Utilities

* Removed MSUTests, as it wasnt an actual tests package, it'll come back soon(tm)
* Github package updated to use ThunderKit version 7.0.0 or Greater

## Runtime:
* Fixed issue where ``BaseBuffBodyBehaviour`` would throw exceptions under certain circumstances.
* Added a ``GetEnabledExpansions`` method thatt returns all the enabled expansions for a run inside MSUtil
* Fixed mutliple isssues with EventtCard's IsAvailable() method
* Added Implicit ``bool`` and ``UnityEngine.Object`` casts to AddressableAssets
* Added components for creating and manipulating vanilla assets inside scenes
    * ``AddressableInjector``, for injecting an AddressableAsset to a component's field
    * ``CameraInstantiator``, which instantiates the ror2 camera prefab for using PostProcessing
        * This component should exist in editor only and not on release builds.
    * ``InstantiateAddressablePrefab``, for Instantiating prefabs
    * ``SurfaceDefInjector``, for injecting a surface def address to multiple GameObjects
    * These are untested, report bugs if necesary
* Removed a large amount of Debug related code, which now exists in Debug development builds.
* Added missing ``EventDirectorCategorySelection`` for Artifact Reliquary
* Marked event Actions on module bases as obsolete, replaced by ``ResourceAvailability``.
* Marked ``RemoveIfNottInCollection`` method as obsolete, as its wrongly named.
* Removed config option for enabling debug features, as to obtain them you must build MSU on Debug mode
* Added ``MSDCCSPool`` and ``MSDirectorCardCategorySelection`` & ``AddressableSpawnCard``
    * These are used for creating DCCSPools and DirectorCardCategorySelection respectively for custom stages.
    * Untested, report bugs if necesary
* Added a field to ``Eventcard`` to specify a cost multiplier if the event has already played on a stage
* Fixed an issue where Events that should only play once per run could play multiple times

## Editor:
* Added inspectors for ``AddressableInjector``, ``InstantiateAddressablePrefab``
* Added a pipeline to change the BuildMode for StageAssemblies jobs on a Pipeline, which allows to build mods on Debug or Release mode.
* Added ChangeAssemblyBuildMode to ``Release`` & ``GenericContributorBuild`` pipelines
* Added MSU's R2API hard dependencies JSON file into the Editor folder of the package, use this when setting up a MSU project in ThunderKit
* Added a PropertyDrawer for ``AddressableSpawnCard``
* Fixed issue where ``SwapShadersAndStageAssetBundles`` would still add .yaml shaders into the finished bundle.

# '1.2.0' - Item Tier Support

## Runtime:
* Updated to use the R2API Split Assemblies update.
* Added ItemTier support
    * Support is in the form of the ItemTierModule and ItemTierBase
    * ItemTierModule handles loading of ItemTierBases, and implements custom lists that contain the amount of items using said tier, and the current available items in a run.
    * ItemTierBase can be used to specify custom Color entries using R2API's ColorsAPI, alongside a custom pickup display VFX
* Added a deconstruct method for key value pairs.
* Added a nicify string method to MSUtils
* Marked MaterialCopier as Deprecated
* Elites now properly have their ramps set ingame.
* Added the AddressableMaterialShader shader
    * replacement for MaterialCopier
    * Contains a custom field where the address can be inputed
    * Calling "FinalizeMaterialsWithAddressableMaterialShader" method in your assetloader copies the addressable material's properties and shaders to your custom instance.
* Event Related
    * Removed the requiredExpansionDef field from EventCard
    * EventCard's selection weight now ranges between 0 and 100
    * Fixed a major issue where the EventDirector prefab was set to server only (this fix makes events actually network.)
* Fixed TokenModifiers and ConfigurableFields crashing the game if no instance of either was found.
* When a field configurable by ConfigurableFied gets it's value changed, Configurablefield will now apply the new value. (this allows ConfigurableField to work with ROO)
* Added missing XML documentation


# '1.1.2' - Hotfix

## Runtime:
* Fixed issue where event messages wouldnt display properly.

# '1.1.1' - Bug Fixes

## Runtime:
* Event Related:
    * Fixed null reference exception issue with the Event Director on Custom Stages.
    * SetupWeatherController no longer causes issues with Custom Stage
    * Added an X offset for the event messages
    * Event director wont instantiate new events when the teleporter is charged, or when it's charging percent is over 25%
    * Event Cards can now have multiple required Expansion Defs.
    * Added missing EventDirectorCategorySelection for Gilded Coast
    * Fixed most Properties in VanillaEventDirectorCategorySelection returning null
* Token Modifier changes:
    * Marked "AddMod" method as obsolete
    * Now inherits from SearchableAttribute
    * Now works on Properties and Fields
    * Marked StatTypes.Percentage and StatTypes.DivideBy2 as obsolete
    * Added the following StatTypes:
        * DivideByN
        * MultiplyByN
        * AddN
        * SubtractN
    * added a new field for representing the N in the new stat types, this allows mod creators to have a lot more control on the displayed values.
* ConfigurableField attribute now uses SearchableAttribute
* AddressableAssets changes:
    * AddressableAssets' OnAddressableAssetsLoaded no longer runs before initialized sets to true.
    * Added constructors for the bundled in AddressableAssets

## Editor:
* Shader Dictionary now is kept loaded in static memory on domain reloads.
* SwapShadersAndStageAssetbundles will now revert swapped shaders back to normal if an exception is thrown

# '1.1.0' - Void Items

## General:
* Added Tests for MSU
* Not bundled with the Thunderstore Release
* Contains classes for testing out the systems of MSU and the API as a whole

## Runtime:
* AddressableAssets now have a bool to check if it uses a direct reference rather than an addressable reference
* Added a VoidItemBase, for creating Void items
* Added the following extensions:
    * Play for NetworkSoundEventDefs
    * GetItemCount for CharacterBodies
* Event announcements now are properly networked
* Added configuration options for the Event Announcements
    * Opacity reduced to 75%
    * Message size set to 40
    * Y position Offset of 225 (Messages appear right below boss health bars)
* Added a Tri-Planar and CalmWater material controlers, courtesy of jaceDaDorito
* Added missing documentation
* Removed most weather related components, these have been migrated to Starstorm2

## Editor:
* Added a custom property drawer for AddressableAssetDrawers
* Added a Constants file
* Updated ShaderDictionary to use the SerializableShaderWrapper from RoR2EK
* MaterialShaderManager's Upgrade and Downgrade methods now use the correct dictionary

# '1.0.0' - Official Release

* MSU is now a "PackageRepo" in github! this means that it is now heavily recommended to use the repository for creating mods with MSU instead of this release version.
* Updated to Survivors Of The Void (Version 1.2.4)
* Complete Refactoring of the entire codebase.
    
    * Some names have changed
    * Some systems have been redone or checked up.
    * A lot of internal changes on how things work.
    * This just means that 1.0.0 marks the begining of LTS, which means future versions shouldnt break compatibility with older versions.

* Events are now considered to be in a Finished, usable state.
* Complete XML Documentation for all classes except some components
* Improved experience with Scriptable Objects.
* Added a custom Addressables Solution
* Removed redundant features with newest version of R2API
* Removed already deprecated classes.
* Deprecated some existing classes
* Improved loader systems.
* Way, way too many more changes i cant remember currently, a more complete changelog can be found [here](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/Runtime/1.0.0%20Changelog.md)!

# '0.8.0'

* Additions:
    * Added a method on MSUtil for playing a networked sound event def
    * The HGCloudRemap controller now has the option to modify the Src and Dst blend enums.
    * Revamped the CharacterModuleBase class
        * Now allows for proper implementation of Monsters, including having them spawn on stages
        * Added the MonsterDirectorCard scriptable object
* Fixes:
    * Added missing Submodule dependency for UnlockableAPI and DirectorAPI
* Other:
    * Moved the entire codebase and project to the github, instead of being inside Starstorm2's Github
    * Rewrote parts of the ReadMe


# '0.7.0'

* Additions:
    * Now finally comes bundled with proper XML based documentation, huzzah!
    * Added Assets, Content and Language Loaders
        * These classes handle external loading of assets, such as assetbundles and language files
        * ContentLoader works as a simplified version of a class implementing IContentPackProvider, and helps with loading content Asynchronously

* Changes:
    * The AchievementDefs are now added directly to the game using R2API

# '0.6.0'

* Changes:
    * MSU no longer has any kind of dependency on AspectAbilities
    * MSU no longer handles the implementation of an aspect ability by itself
    * Removed dependency on Microsoft.Csharp
    * Event Director:
        * No longer should gain negative amounts of credits on custom difficulties with indexes on the negatives.

* Additions
    * Interfaces:
        * Added IBodyStatArgModifier Interface
            * Used for interacting with R2Api's RecalculateStatsAPI
    * Unlockables:
        * Added an Unlockables Module
        * Unlockables module handles the implementation of UnlockableDefs and the creation of AchievementDefs
        * UnlockableDefs and Achievementdefs are made inside the MSUnlockableDef class
        * Unlockables are registered inside UnlockableBase classes. the norm is also having it's related Achievement as a nested class
        * Unlockables can have dependencies on other ContentBases
        * If a dependency is not enabled, the unlockable will not be added to the game
        * In case the dependency is a custom made content base, you can override OnFailedToCheck() method to handle it.
    * Interactables:
        * Added an Interactables Module
        * Interactable Module handles the implementation of custom Interactables to the game
        * Interactables are created from the MSInteractableDirectorCard, which itself inherits from the InteractableSpawnCard
        * Interactablkes are automatically added to stages via DirectorAPI

# '0.5.1'

* Fixed the Damn Readme file.

* Changes:
    * EventAPI
        * Fixed the Director trying to spawn events when there where no available events.
        * Director no longer spawns when there are no events registered.
    * ItemDisplayModuleBase
        * Changed how vanilla IDRS are populated, theyre not taken directly from the BodyCatalog when its initialized.
        * This in turn enables people to add IDRS to other characterBodies from mods.
        * Deprecated "PopulateVanillaIDRSFromAssetBundle()"
    * MSIDRSUtil
        * Deprecated as we're trying to change the standard on how modded IDRS are done

# '0.5.0'

~~* Additions:
    * Added Event system API (*Look, I normally don't do this, okay? I don't really know what else has been done , but this is Starstorm 2's Event API, forcefully ripped out and put in a place where YOU can use it. There is NO documentation. I don't even know if it works. But you can (probably) use it to do cool stuff!
     ...I hope Nebby forgives me for this one.)~~

No, I do not.

Actual changelog:

* Additions:
    * Added the ability to extend from the MoonstormItemManager component.
        * Extending from the manager requires you to extend from the "ManagerExtension" component.
        * Immediate References to the characterBody attatched to the manager extension, the manager itself as well.
        * Virtual methods for GetInterfaces, CheckForItems and CheckForBuffs.
    * Added the EventAPI from Starstorm2Nightly into MSU.
        * The Event API itself is not documented and very much WIP.
        * EventAPI should have everything to add custom events.
        * EventAPI works via a custom director, events themselves are simply entity states.
        * All Events should inherit from the GenericEvent entitystate, which is found in the EntityStates.Events namespace.
* Changes
    * Artifact Content Base:
        * Added OnArtifactEnabled() and OnArtifactDisabled() abstract methods, subscribe and unsuscribe from hooks in these methods. System closely resembles how the Artifact Managers of RoR2 Work.
        * Added an Abstract field for an ArtifactCode from R2API's ArtifactCodeAPI, can be left null.
    * Artifact Module Base:
        * Added some actual hooks onto the RunArtifactManager.
    * Pickups Module Base: Added an Event when the ItemManager is added.
    * Material Tester:
        * Can no longer be spawned outside of runs
        * Renderer is no longer null by default
        * Can now be destroyed easily by enabling the "DestroyOnEnable" component.

# '0.4.1'

* Additions:
    * Added the StageModuleBase & StageBase
        * Used for handling custom stages
        * Compatible with ROS
* Changes:
    * Marked the MSAspectAbilityDataHolder as Deprecated, will be removed on the next major update.
    * Now Dependant on [Microsoft CSharp](https://thunderstore.io/package/RiskofThunder/Microsoft_CSharp/)
    * Changed how Elite Equipments get initialized
        * This Retroactively fixes an issue where, if the Elite Equipment Base overrides the AddItemBehavior method, but its not fully initialized (like disabling it from a config) it would add the item behavior regardless ((Example on the issue)[https://github.com/swuff-star/LostInTransit/issues/2])
    * Completely Revamped the Dynamic Description attribute.
        * Now called the "TokenModifier" attribute.
        * Used on Fields that are public & static
        * Requires the following arguments
            * String: the Token to modify
            * StatType: Used for modifying the value held in the field
                * Default: No changes are made
                * Percentage: The value on the field is multiplied by 100
                * DivideBy2: The value on the field is divided by 2
                * If you need a specific stat type, ask it in the starstorm discord and we might add it.
            * FormatIndex: the index used for formatting.
        * Should technically work with any mod.
        * Not usable on mods that load their language via LanguageAPI (Due to languageAPI's string by tokens dictionaries being private.)
* Bug Fixes: 
    * Fixed an issue where moonstorm dependant mods would try to access MSUtil on the Moonstorm.Utilities namespace despite being on the Moonstorm namespace 

# '0.4.0'

* Added ConfigurableField attribute
    * Used for automatically creating config options for fields.
* Added DynamicDescription attribute
    * Used for dynamically modifying the description of an item via the use of formatting, and provided fields.


# '0.3.0'

* Rewrote a lot of the Elite related code to allow for more pleasant and balanced behaviors.
    * Fixed Elite Ramps not Reseting properly when grabbing an MSEliteEquipment and then grabbing a vanilla one.
    * Added Tooltips for the MSEliteDef
* Added an Opaque Cloud Remap runtime editor. (OCR are deprecated, ghor recommends using regular cloud remaps instead).
* Projectiles with CharacterBody components now get added to the Serializable Content Pack's CharacterBody prefabs.
* Added IOnIncomingDamageOtherServerReceiver
    * Used to modify the incoming damage of soon to be Victims in the damage report, it is similar to the IOnIncomingDamage interface.
* Almost all classes are now documented, However, MSU does not come with XML documentation yet.
* Made MoonstormEditorUtils Dependant on MoonstormSharedUtils.
* Changes to the IDRS System.
    * The ItemDisplayPrefab scriptable object has been revamped to a key asset display pair holder.
    * The KeyAssetDisplayPairHolder can be given to the IDRS module and it'll populate both the key asset dictionary and the display prefab dictionary.
    * This can be used for external mods that dont directl depend on MSU to populate the item display dictionary. 

# '0.2.1'

* Re-Added the MSAspectAbility, now named "MSAspectAbilityDataHolder"
    * Only holds data, doesnt use aspect abilities at all.
    * Used for elite equipments.
* Fixed an issue where the EliteModuleBase wouldnt register new elites.
* Fixed an issue where the ItemManager would not properly obtain new  StatItemBehavior interfaces on buff removal.
* Removed EditorUtils until further notice.
* General internal changes

# '0.2.0'

* Deprecated MSAspectAbility due to issues with initalization of the mod.
    * It has been replaced by an Animation curve asset and a simple float for AIMaxUseDistance
* Fixed an issue where MSIDRS/SIDRS would not be able to retrieve their display prefab correctly.
* Changed any references to definitions adding to content pack to use the content pack's name.
* Added more material controllers, courtesy of Vale-X
* Removed abstract field from module abses
* Module bases now use SystemInitializer attribute

# '0.0.1'

* Initial Release
