## **>`rangedAttacks` and `triggerModes`**
If you don't know what those are, or how they work, first read [this](https://github.com/Seijaxx/TriggerModeControl/wiki/rangedAttacks-and-triggerModes) primer.

# Using this framework:
To add functionalities introduced by Trigger Mode Control to your gun, you'll only have to add the relative tag/s to its record.
This can be done by any viable means, meaning mainly TweakXL or Cyber Engine Tweaks. 
For the sake of brevity, this guide will use TweakXL's yaml syntax for its examples.

## **> ManualTriggerSwap**
The `ManualTriggerSwap` tag will prevent the weapon from automatically switching trigger types when changing aiming state, and will instead give manual control of them to the player (through the keybind dedicated to this mod).
Any weapon with multiple triggermodes can use this, be it like the Osprey (swapping between fullauto and burst) or any Tech weapon swapping between their primary and their charge secondary.
```yaml
Items.Weapon_Record:
  tags:
    - !append ManualTriggerSwap
```
## **> NoAutomaticReload**
The weapon won't start reloading automatically once the last shot in the magazine is fired.

Either manual reload or trying to fire the empty weapon again, is needed.

## **> ForceAuto**
To make your firemode keep firing as long as trigger is held (regardless of it actually being TriggerMode.FullAuto) add the `ForceAutoPrimary` and/or `ForceAutoSecondary` tag/s to the record of the weapon in question: 
```yaml
Items.Weapon_Record:
  tags:
    - !append ForceAutoPrimary
    - !append ForceAutoSecondary
```
(can be used to produce auto-chaining Bursts and Charges, implement FullAuto out of a SemiAuto/Burst when FullAuto recoil would glitch,... )

## **> RemoveAuto**
`RemoveAutoPrimary` and `RemoveAutoSecondary` tag/s can be similarly used to have automatic fire behave like semiauto, on the specified triggermode.

(opposite workaround for recoil animations)

## **> ProtectedAttackPackage**
The attack package of the weapon will no longer be overwritten by `OverrideRangedAttackPackageEffector`.

(most egregious offender is the Firecracker PL mod, that would remove your custom bullets on application)

## **> AimingBoundAttacks**
The `AimingBoundAttacks` tag will tie the attacks to the current aiming state, rather than the relative trigger modes.
```yaml
Items.Weapon_Record:
  tags:
    - !append ManualTriggerSwap
    - !append AimingBoundAttacks
```
**Example of use:** if your gun is defined as having a fullauto primary trigger shooting standard bullets, and a secondary semiauto trigger shotting explosive bullets, adding this second tag to it will result in 4 possible player-selectable behaviours:
1. fullauto standard hipfire 
2. fullauto explosive aimedfire
3. semiauto standard hipfire
4. semiauto explosive aimedfire

# **[Why is this a framework?](https://github.com/Seijaxx/TriggerModeControl/wiki/Why-is-this-a-framework%3F)**