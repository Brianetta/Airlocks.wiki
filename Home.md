# Airlock Manager

## Overview

Features:

- State-machine based airlocks that always sequence correctly
- Fault detection and leak detection
- Highly configurable; all components are optional
- Full status displays

Components that can be included:

- All airtight doors that are present in the game, including the large ones
- Any form of display, including panels, cockpits, sci-fi buttons, etc
- Air vents, for lossless operation
- Oxygen tanks
- Warning lights
- **All of these are optional**

To set up an airlock, each of the component blocks of the airlock must have an `[Airlock]` ini-style configuration in its Custom Data area. Each block's Custom Data defines which airlock (or airlocks) it is part of, and any specific details that pertain to that block's role in an airlock.

An airlock controls access to an airtight space, by ensuring that there is always an intact airtight barrier between that space and the space outside. This prevents loss of pressure, while allowing an astronaut or a vehicle to traverse.

## Airlock states

The Airlock Manager runs a state machine, and each airlock can be in one given state at a time. In normal operation, the states are:

* **High** - the airlock is nominally at high pressure, and the inside doors are unlocked and may be opened. The outside doors are locked closed.
* **Low** - the airlock is nominally at vacuum (or low pressure), and the outside doors are unlocked and may be opened. The inside doors are locked closed.
* **Rising** - the airlock is transitioning from **Low** to **High**. The doors will be closing, or locked closed. If the doors have closed and there is an air vent, it will be increasing the pressure.
* **Falling** - the  airlock is transitioning from **High** to **Low**. The doors will be closing, or locked closed. If the doors have closed and there is an air vent, it will be redusing the pressure.

There are some hidden states that govern the normal operational behaviour of doors and vents, but the user isn't required to know of them.

There are also some abnormal operation states. These are:

* **Open** - requested by the user, all of the airlock doors are unlocked and the pressure is not managed.
* **Fault** - A configured block making up part of the airlock is damaged beyond function, or is missing. All doors remain locked closed as a failsafe.
* **Leak** - The airlock's air vent has detected an airtightness failure. All doors remain locked closed as a failsafe.

In the case of **Leak** or **Fault**, the airlock can still be operated, but will likely end up in the same state unless an engineer corrects the cause of the problem.

## Common Configuration

The configuration required by all component blocks in the airlock is the `[Airlock]` header, and the name of the airlock. If an airlock name is not specified, an airlock named `airlock` will be created. Airlock names can contain spaces. They are not case sensitive, and the case that is displayed will be taken from the first detected block in that airlock.

```ini
[Airlock]
airlock=Main Dock
```

## Doors

A useful airlock will include at least one door, and usually at least two. To technically be an airlock, at least two doors are required, one inside and one outside. The Airlock Manager will ensure that, during normal operation, the inside door or doors are never open at the same time as the outside door or doors, ensuring that there is always an airtight barrier to the space that it is protecting.

Each door is either an inside door, or an outside door. In normal operation, when the inside doors of an airlock are unlocked, the outside doors of that airlock are closed and locked. When the outside doors of an airlock are unlocked, the inside doors of that airlock are closed and locked.

It is possible to configure an airlock with only an outer door. This would behave much like early Gemini and Apollo space capsules, where the entire cabin is decompressed to allow astronauts to leave the vehicle.

It is also possible to configure an airlock with only an inner door. This can be used in a pressurized environment to create a vacuum chamber, although for technical reason these aren't as useful as they might seem in Space Engineers.

Doors in an airlock will open automatically when they are unlocked, unless they are configured not to.

A door can be specified as an interior door using the `side` configuration option. If `side` is missing, or the value of `side` begins with the letters "in" (not case sensitive), then the door is an inside door, otherwise it is an outside door. This allows explicit parings of words to include `inside`/`outside`, `inner`/`outer` or `interior`/`exterior`, among others.

A sample interior door:

```ini
[Airlock]
airlock=Main Dock
side=inner
```

A sample exterior door:

```ini
[Airlock]
airlock=Main Dock
side=outer
```

If you have a door which you do not want to automatically be opened when unlocked by the airlock manager, the `auto-open` option can be used. It accepts wither `true` or `false` as valid values. This feature is useful when airlocks are operated where risk of ingress by unauthorised engineers is a risk. It is also useful if the airlock contains both small, fast-operating doors on the same side as large, slow doors such as Gates or Airtight Hangar Doors. These doors can be left cclosed if it's likely that the airlock will be cycled frequently without requiring their use.

```ini
[Airlock]
airlock=Main Dock
side=outer
auto-open=false
```

## Air vents

An air vent adds two important capabilities to an airlock. The first is the ability for the airlock to detect and react to leaks, which can be an important failsafe. The second is the ability to remove the air within the airlock, allowing the airlock to operate without loss of air. It is not necessary to configure the actions of the air vent. If required, the `RemainActive` setting can be configured to `always`, `high`, `low` or `never`.

If set to `low`, the air vent will remain enabled on depressurise after the airlock has cycled to low. This can be used to refill depleted oxygen tanks from the outside atmosphere.

If set to `high`, the air vent will remain enabled after the airlock has cycled to high. This is useful in a small ship or station, where the airlock vent will double up as the main cabin vent.

If set to `always`, the air vent will remain activ in both the cases given above.

Setting `RemainActive` to `never` is the same as not configuring it.

```ini
[Airlock]
airlock=Main Dock
remainactive=high
```

## Oxygen tanks

An oxygen tank is required for a vent to effectively depressurise an airlock. There is no requirement for a tank to be configured as part of the airlock, but if one is, the airlock can stop pressurising early if it knows that the tank is empty, or stop depressurizing early if it knows that the tank is full. This allows the airlock to operate in a lossy fashion if necessary.

Because an oxygen tank can comfortably service many airlocks, we can use the alternative plural configuration for specifying more than one airlock.

```ini
[Airlock]
airlocks=Main Dock,Side Entrance
```

## Warning lights

Any lights configured as part of an airlock will be illuminated orange yellow while all doors are closing, and red while the airlock is being depressurised. At other times, the light will be turned off. It is recommended that warning lights are only used in airlocks with large, slow doors or with large internal volumes, otherwise the light will not be illuminated for long at all. Rotating beacons are ideal; it's best of other types of light are separately configured with a blink interval in order to be sufficiently noticeable.

## Displays

The current state of an airlock can be displayed in a variety of formats on any sort of screen, be it an LCD panel, a cockpit screen or a sci-fi button. Background colours are used to show the current airlock state, and the screen can show a varying amount of information about the airlock. When the airlock's doors are closing, or the air is being removed, a yellow warning triangle will also be displayed.

There are four defined screen formats, and two global options.

The global options are added to the `[Airlock]` section of the Airlock Manager's own programmable block's Custom Data. `shownames` and `usecolours` (which can be Americanized to `usecolors`) both take `true` or `false`, the defaults being `true`.

When `shownames` is set to false, the airlock's displays will not show the name of the airlock at the top of the display, just the current status. It will always display the airlock's name when set to the debug format.

When `usecolours` is set to false, the Airlock Manager will not change the background colour of any displays, nor will it add a warning icon when thedoors are closing or the pressure is falling. This allows the engineer to choose their own backgrounds, or even have them managed by some other programmable block. The background colours and symbols are never used on a display configured with the debug format.

Global options are entered in the Custom Data field of the Airlock Manager's programmable block. That programmable block cannot be configured as an airlock's display, since it is used for configuration output.

```ini
[Airlock]
usecolours=true
shownames=true
```

The `format` option for each individual block applies to every display on that block. So for example, all the buttons on a Sci-Fi Button Panel, or the screens on a cockpit, will all have the same format as each other if they are used by any airlock.

The `format` configuration option can take one of the following four values.

- `MultiLine` is the default value, and is used if an invalid option is specified. It displays five lines
    - The word "Airlock:", name of the airlock (if configured globally)
    - The current state of the airlock
    - An "Inner doors:" heading
    - A list of door states (open, closed, opening, closing) and a fault indicator if detected, for each inner door
    - An "Outer doors:" heading
    - A list of door states (open, closed, opening, closing) and a fault indicator if detected, for each outer door
- `OneLine` displays a single line, showing the name of the airlock (if configured globally) followed by its state.
- `None` displays nothing. It allows the engineer to specify their own text, while still controlling the background colour and symbols.
- `Debug` displays a heading, a list of inner doors and outer doors by name (one per line), and details of the air vents and oxygen tanks use dby the airlock.

A small grid corner display might be configured this way:

```ini
[Airlock]
airlock=Small Airlock
format=oneline
```

For blocks with more than one display, the display can be selected with a display option and the name of the airlock that it will be displaying for. Displays are numbered from 0, in the order that they are specified in the block's terminal (which isn't necessarily the same as their physical layout). The display options are the word display followed by their number, sich as `display0`. It is important that the name or names of the airlocks are included using the singular `airlock` option or the plural `airlocks` option. If they are not, there is a small chance that the displays won't be used by their airlock at all.

A sci-fi button panel with airlock status being shown on the left-most and right-most displays might be configured this way:

```ini
[Airlock]
airlocks=Main Dock,Side Entrance
display0=Main Dock
display3=Side Entrance
```

Engineers are encouraged to alter the font, font size and alignment of each display to show what's required. The text size and padding options can be used to select only the first line or two of the MultiLine format, which acts as an additional format option.

## Input

Buttons, sensors and cockpit toolbars can all be used to request specific states for the airlock, or to cycle it between the **High** and **Low** state. One sensor is generally enough to operate a small airlock in both directions. Two buttons is a minimum where access is needed from both sides, but a third button is needed to cycle the airlock from within unless both of those buttons can be reached from inside the airlock. The following arguments can be used with the programmable block's "Run" action slots. If your airlock has a name with spaces in it, it will need double quotes to work properly.

* `populate` will re-scan all the blocks on the current construct (the programmable block's grid and any subgrids, except those attached through connectors) and rebuild all airlocks. This is quicker than a recompile, and is useful if you have made any changes to the custom data of any airlock component, or have added new blocks to an airlock, or configured new airlocks. It will also recover from a detected fault if you have deliberately removed a block from an airlock.
* `high "Airlock Name"` will cause an airlock named "Airlock Name" to cycle to the **High** state. Even if the airlock is busy closing doors or pumping air, it should switch task immediately.
* `low "Airlock Name"` will cause an airlock named "Airlock Name" to cycle to the **Low** state. Even if the airlock is busy closing doors or pumping air, it should switch task immediately.
* `open "Airlock Name"` will cause an airlock names "Airlock Name" to immediately unlock and open its doors, and disable its air vents, switching to the **Open** state. Care should be taken when configuring this option; it can promptly vent an entire spaceraft's atmosphere into space.
* `cycle "Airlock Name"` will cause an airlock to "change direction". That is to say, it if is in the **High** state, it will cycle to the **Low** state, and *vice versa*. If it is in the **Open** state, or in either fault state, it will attempt to cycle to the **Low** state.