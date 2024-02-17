## > To lower the barrier of entry to this tech
Adding this framework as a requirement to their mods, allows modders to refocus on the guns themselves instead of having to delve into redscript classes in order to set something like this up.

## > To avoid the risks (and costs) of multiple implementations
Having multiple modders wrap and replace the same functions, in order to make their weapon mods completely standalone, would be a nightmare... and in all probability actually make them incompatible between themselves.

## > To micromanage past current technical limitations
Modders interested in realizing weapons that use these functionalities should pay special attention to two criticalities:
- **Sounds**: because firing sounds can glitch when firing with a dramatically shorter cycletime than the one of their original gun (ie: turning a gun of a semiauto-only type into fullauto or burst)
- **StatModifiers**: because some StatModifiers only apply to the secondary firemode, and will continue to do so even when that changes (or doesn't). Some only apply while aiming, a couple are named after "secondary" but are actually secretly tied to aiming state.

All of these things can be managed and worked around (ie: using the `audioName` of another gun, tweaking tweakdb values,...) but require interested modders to smooth the adaptation of existing weapons to this new functions.