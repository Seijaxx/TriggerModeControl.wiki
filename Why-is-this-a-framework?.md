## > To lower the barrier of entry to this tech
Adding this framework as a requirement to their mods, allows modders to refocus on the guns themselves instead of having to delve into redscript classes in order to set something like this up.

## > To avoid the risks (and costs) of multiple implementations
Having multiple modders wrap and replace the same functions, in order to make their weapon mods completely standalone, would be a nightmare... and in all probability actually make them incompatible with each other.

## > To offer solutions past current technical limitations
Natively, a couple of weapon stats can be specified as different from primary to secondary firing mode (mainly concerning Burst and Charge). 
This mod allows for the making of any `ConstatStatModifer` that applies only to the secondary firemode, by using `$base: BaseStats.IsSecondaryDependantStatModifier` instead of `$type: ConstantStatModifier`.
For example:
```yaml 
  - $base: BaseStats.IsSecondaryDependantStatModifier
    statType: BaseStats.CycleTimeBonus
    modifierType: Additive
   value: 2.0
```
Recoil animations can be problematic too, due to the way they're separated by firing mode by the game. You might have to apply a workaround to avoid seeing exaggerated recoil animations (either a ForceAuto tag from this mod or setting up a single-shot burst instead of a SemiAuto)

## > To fix Sounds
Weapon sound packages have different fields for the sounds of the different firemodes, and weapon-trigger combinations that aren't natively used aren't natively filled. 
Whoever starts playing around with different trigger types, eventually finds their prototype going mute or missing a charging sound. 

This framework adds all missing sounds passively so, just having it installed, allows for all combinations of weapons and trigger types and charges and silencers. 

(without overwriting the archive files, so update-safe and compatible with all additions/modifications that do use archive files to add/change sounds)