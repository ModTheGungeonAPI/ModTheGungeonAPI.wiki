# Updating your mod from Mod the Gungeon to BepInEx.
1. Remove all of your mod's references in Visual Studio. 
2. For the new references you will need:
   * `0Harmony.dll`, `BepInEx.dll`, `Mono.Cecil.dll`, `MonoMod.RuntimeDetour.dll` and `MonoMod.Utils.dll` from your BepInEx's core folder
   * `UnityEngine.dll`, `UnityEngine.CoreModule.dll`, `UnityEngine.ParticleSystemModule.dll`, `UnityEngine.IMGUIModule.dll`, `UnityEngine.SharedInternalsModule.dll`, `UnityEngine.TextRenderingModule.dll` and `UnityEngine.ImageConversionModule.dll` from your game's Managed Data folder (Game directory -> EtG_Data -> Managed)
   * For `Assembly-CSharp.dll`, you can either use the one that's in Managed Data, or you can use the publicized dll. To get it you can @ me in the modding general channel of the Mod the Gungeon server. This is not a permanent solution as we eventually plan to move all of the dlls required to NuGet, including the stripped and publicized `Assembly-CSharp.dll`. Do know that if you use it you will have to rewrite like at least 50% of all override methods you have (switch them from protected to public) so a stripped dll is not recommended for big mods.
   * And lastly, for the MtG references, you need to reference `ModTheGungeonAPI.dll` from the zip you download from thunderstore.
3. Go to your Module class and change its parent class from `ETGModule` to `BaseUnityPlugin` (needs a using reference to `BepInEx`) and add `[BepInPlugin(GUID, NAME, VERSION)]` and `[BepInDependency("etgmodding.etg.mtgapi")]` before the line where the class is defined. Then, create three const string variables named `GUID`, `NAME` and `VERSION` in your module. `GUID` is the "internal name" for your mod and should be formatted like `creator.game.mod` (example: `spapi.etg.examplemod`). `NAME` is the "displayed name" for your mod and will show in the enabled mods menu as well as the BepInEx loading console. `NAME` can be whatever you want and doesn’t follow a strict format. `VERSION` is well, your mod's version. `VERSION` should be formatted like `bigupdate.smallupdate.patch`, starting at 1.0.0 for release version.
4. Delete the `Exit()` method from your module, rename your `Init()` method to `Awake()` and then remove the override keywords from `Start()` and `Awake()` (former `Init()`).
5. Cut everything from your `Start()` method, create a new `public void` method named `GMStart()` with a `GameManager` argument and paste everything from `Start()` into `GMStart()`. Then, in your `Start()` method, call `ETGModMainBehaviour.WaitForGameManagerStart(GMStart)`
6. If your mod adds any guns that use MTG's automatic sprite adding system (aka through the folder named `sprites` in your mod's folder), then before adding any of the guns, you need to call `ETGMod.Assets.SetupSpritesFromFolder(Path.Combine(this.FolderPath(), "sprites"))`
7. If your mod adds any projectiles with custom sprites, they will not load. The fix for this issue depends on your version of projectile sprite setup.
   * If your mod uses the Basic Gun version of the sprite setup (your projectile sprite toolbox class doesn’t have a method named `SetupProjectileSpriteDefinition()` or `SetupDefinitionForProjectileSprite()`), then add these two lines of code to your `SetProjectileSpriteRight` method after `tk2dSpriteDefinition` is defined, but before the two last lines:
     ```cs
     tk2dSpriteDefinition.materialInst.mainTexture = proj.GetAnySprite().CurrentSprite.materialInst.mainTexture;
     tk2dSpriteDefinition.uvs = proj.GetAnySprite().CurrentSprite.uvs.ToArray();
     ```
   * If your mod uses the pastebin version of the sprite setup (your projectile sprite toolbox class has a method named `SetupProjectileSpriteDefinition()` or `SetupDefinitionForProjectileSprite()`), add these two lines of code to that method after `def` is defined, but before the last two lines:
     ```cs
     def.materialInst.mainTexture = ETGMod.Databases.Items.ProjectileCollection.inst.spriteDefinitions[id].materialInst.mainTexture;
     def.uvs = ETGMod.Databases.Items.ProjectileCollection.inst.spriteDefinitions[id].uvs.ToArray();
     ```cs
If you face any problems after doing this, you can @ me in the modding general channel of the Mod the Gungeon discord.