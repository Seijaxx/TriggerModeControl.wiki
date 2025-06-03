## **>`rangedAttacks` and `triggerModes`**
If you don't know what those are, or how they work, first read [this](https://github.com/Seijaxx/TriggerModeControl/wiki/rangedAttacks-and-triggerModes) primer.

# Using this framework:
To add functionalities introduced by Trigger Mode Control to your gun, you'll only need to add the relative tag/s to its record.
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
## **> ForceAuto**
To make your firemode keep firing as long as trigger is held (regardless of it actually being TriggerMode.FullAuto) add the `ForceAutoPrimary` and/or `ForceAutoSecondary` tag/s to the record of the weapon in question: 
```yaml
Items.Weapon_Record:
  tags:
    - !append ForceAutoPrimary
    - !append ForceAutoSecondary
```
> [!TIP]
> Can be used to avoid recoil animation glitches (by implementing a FullAuto out of a `TriggerMode.SemiAuto`/`Burst`/`Charge`), as well as produce new firining modes (auto-chaining Bursts and Charges,... ) 

## **> RemoveAuto**
`RemoveAutoPrimary` and `RemoveAutoSecondary` tag/s can be similarly used to have FullAuto behave like SemiAuto, on the specified triggermode.

(opposite workaround for recoil animations) 

## **> InstantCharge**
`InstantChargePrimary` and `InstantChargeSecondary` tag/s will similarly make Charge behave like SemiAuto, on the specified triggermode.
> [!WARNING]  
> The shots will be fully charged instantly, so if you're only using this to workaround the recoil animations, you should take care to also multiply by 0 stats like `CanControlFullyChargedWeapon`, `ChargeMultiplier` and `ChargeFullMultiplier`. 

## **> NoAutomaticReload**
The weapon won't start reloading automatically once the last shot in the magazine is fired.

Either manual reload or trying to fire the empty weapon again, is needed.

## **> UnslowableCharge**
Weapons with
```yaml
Items.Weapon_Record:
  tags:
    - !append UnslowableChargePrimary
    - !append UnslowableChargeSecondary
```
won't see their charge time be slowed during sandevistan's time dilation.

## **> ProtectedAttackPackage**
The attack package of the weapon will no longer be overwritten by `OverrideRangedAttackPackageEffector`.

(most egregious offender is the Firecracker PL mod, that would remove your custom bullets on application)

## **> ResetChargeOnSwap**
The weapon will lose all current charge immediately on the changing of attack mode.

(useful when you're implementing different `BaseStats.ChargeMinValueBonus` values across triggers)

## **> GradualChargeDecay**
The weapon will lose charge gradually (if still quickly) after a charged shot, instead of emptying it immediately. 

## **> PartialChargeFire**
The weapon will allow firing (and recharging the shot) even while the there's still charge remaining. 

## **> ForceInstantDischarge**
`ForceInstantDischargePrimary` and `ForceInstantDischargeSecondary` tags.

The weapon will be forced to flush all remaining charge after the first bullet shot with the mentioned attack mode. 
> [!WARNING]  
> Weapons like the Quasar normally possess slow draining charge in order to have multiple shots benefit from the charge bonuses. Using this makes only the first bullet of the series be charged. 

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