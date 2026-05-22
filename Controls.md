Scorpion Engine supports a wide variety of control schemes across all of the target platforms.

# Setting the number of controllers

In order to save Codeblocks memory, you'll want the number of controllers set to as few as possible. The number of controls can be set on the Project tab.

NeoGeo should support four players though in practice it's rare for NeoGeo hardware to implement this.

You also need to set the control scheme you want in codeblocks using the ControlMode command in order to ensure, for example, the parallel port or Octodapter is selected.

# Supported Devices

## Joystick

The default joystick for each system is supported. Amiga supports one-three button sticks alongside the CD32 pad, Mega Drive supports three and six button pads, NeoGeo supports the regular four button pads.

Note that the third button an Amiga pad has no counterpart on the CD32 pad (first and second map to Red and Blue respectively), if you implement support for three button pads you may want to consider selecting a button on the CD32 pad like Green or Play to have the same function.

## Extra Button Pads (CD32 and Mega Drive)

Because CD32 buttons occur a fair bit of overhead, and Mega Drive six button pads occur a little more overhead, by default these buttons are ignored. You can opt to read those extra buttons anyway on the Project tab.

Note that, if it happens that those controls are absent anyway, no additional overhead will occur.

## Keyboard

Keyboard is only supported on Amiga currently, and can only be configured through project commands (see below).

## Mouse

Currently, mouse support is only on Amiga, though Mega Drive support will come in future. You'll want to have at least two controls configured on the project tab. The attack command in actors will trigger from the left mouse button.

## Multitaps

All platforms support two players by default, but multitap devices and special hardware can increase that.

### Amiga Parallel Port adapter

The Amiga Parallel Port adapter (used by games such as 'Dynablaster') supports two joysticks, alongside the two the Amiga can already support for a maximum of four players.

The Amiga Parallel Port adapter can be emulated in WinUAE by selecting options for Emulated Parallel Port adapter in the control tab.

### Amiga Octodapter

The Amiga Octodapter supports up to ten joysticks, alongside the two that the Amiga already supports for a maximum of twelve players.

As of writing (23rd May 2026), the Octodapter is not supported in WinUAE, so there's no way to emulate a ten player game. A real Octodapter is needed.

### Mega Drive Sega Multitap

The Sega Multitap can support four-five players if one is attached, and eight players if two are attached.

### Mega Drive EA Multitap

The EA Multitap can support four players if one is attached.

### NeoGeo Four Player

For the rare NeoGeo hardware that supports four players, four player controls should "just work".

# Commands

Commands are configured on the project tab, and are a convienient way to trigger logic whenever a button is pressed or released. They are currently the only way to support Amiga Keyboards.

Note that they only activate when gameplay is running, they do not currently run when only panels are loaded. In many cases reading controls in Codeblocks are a better way of implementing custom controls.

# Reading Controls in Codeblocks

Controls can be read in codeblocks including the direction and extended buttons.

Here are some examples. You can replace Control1 with PlayerControl, ActorControl, NewControl, ProjectileControl or the number of the control that you're interested in.

| Example           | Explanation           |
| ----------------- | --------------------- |
| if Control1_X < 0 | Joystick is held left  |
| if Control1_X > 0 | Joystick is held right |
| if Control1_Y < 0 | Joystick is held up    |
| if Control1_Y > 0 | Joystick is held down  |
| if Control1_Y | Joystick is held up or down but not idle |
| if Control1Fire == Button_Hit | Fire button has just been pressed this frame |
| if Control1Fire == Button_Down | Fire button is being held |
| if Control1Jump == Button_Hit | Jump button has just been pressed this frame |
| if Control1Jump == Button_Down | Jump button is being held |
| if Control1_Buttons BITTST CD32_Blue | CD32 Blue button is being held |
| if Control1_Buttons BITTST MegaDrive_B | Mega Drive B button is being held |
| if Control1_Buttons BITTST NeoGeo_B | NeoGeo B button is being held |
| if Control1_HitButtons BITTST Joy_Up | Up direction has been hit this frame |
| if Control1_HitButtons BITTST CD32_Play | CD32 Play has been hit this frame |
| if Control1_HitButtons BITTST MegaDrive_Start | Mega Drive Start button has been hit this frame |
| if Control1_HitButtons BITTST NeoGeo_Start | NeoGeo Start button has been hit this frame |

[[Autodocs]] has the complete list of constants for Joystick fire buttons.

# Speed/Acceleration boosts

Controls can be given "boosts" for both speed and acceleration. These can be negative to simulate effects such as ice floors.

You can configure the boosts in the control section, a boost of "0" simply means use whatever default speed/acceleration is in the actor tab, otherwise this increases or decreases the amount.

# "Control 0"

Control0 is a special case that Scorpion will never automatically set and is always available regardless of how many controllers are configured. 

It can be used to implement bots that control the player either as competitors or in cutscenes - for example the variables above can be set, so "control0_x" could be set to 1 to force a bot player to move right.
