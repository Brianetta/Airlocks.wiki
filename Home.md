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

A door can be specified as an interior door using the `side` configuration option. If the value of `side` begins with the letters "in" (not case sensitive) then the door is an inside door, otherwise it is an outside door. This allows explicit parings of words to include `inside`/`outside`, `inner`/`outer` or `interior`/`exterior`, among others.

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

## Air vents

An air vent adds two important capabilities to an airlock. The first is the ability for the airlock to detect and react to leaks, which can be an important failsafe. The second is the ability to remove the air within the airlock, allowing the airlock to operate without loss of air.

```ini
[Airlock]
airlock=Main Dock
side=outer
auto-open=false
```

## Oxygen tanks

An oxygen tank is required for a vent to effectively depressurise an airlock. Ther eis no requirement for a tank to be configured as part of the airlock, but if one is, the airlock can stop pressurising early if it knows that the tank is empty, or stop depressurizing early if it knows that the tank is full. This allows the airlock to operate in a lossy fashion if necessary.

## Displays

The current state of an airlock can be displayed in a variety of formats on any sort of screen, be it an LCD panel, a cockpit screen or a sci-fi button. Colours and symbols are used, and the screen can show a varying amount of information about the airlock.

## Input

Buttons, sensors and cockpit toolbars can all be used to request specific states for the airlock, or to cycle it between the **High** and **Low** state. One sensor is generally enough to operate a small airlock in both directions. Two buttons is a minimum where access is needed from both sides, but a third button is needed to cycle the airlock from within unless both of those buttons can be reached from inside the airlock.