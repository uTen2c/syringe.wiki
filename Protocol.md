# S2C

## Display Message

`syringe:message/display`

| Field Name | Field Type | Notes |
| --- | --- | --- |
| ID         | String | |
| Message    | [Chat](https://wiki.vg/Chat) | |
| Shadow     | Boolean | |
| Size | Float | Scale |
| Line Height | Int | 1 is 1px |
| Position | Enum | Message Position (see below) |
| Offset X | Int | |
| Offset Y | Int |
| Fade in | Long | Number of milliseconds |

Message Position:

| Value | Name |
| --- | --- |
| 0 | Top Left |
| 1 | Top Center |
| 2 | Top Right |
| 3 | Middle Left |
| 4 | Middle Center |
| 5 | Middle Right |
| 6 | Bottom Left |
| 7 | Bottom Center |
| 8 | Bottom Right |

## Discard Message

`syringe:message/discard`

| Field Name | Field Type | Notes |
| --- | --- | --- |
| ID | String | |
| Fade out | Long | Number of milliseconds |

## Clear Message

`syringe:message/clear`

## Register Keybinding

`syringe:keybinding/register`

| Field Name | Field Type | Notes |
| --- | --- | --- |
| Key Binding Count | VarInt | Size of the following array. |
| Key Bindings | Array of Key binding | An array of key binding. (see below) |

Key binding:
| Field Name | Field Type | Notes |
| --- | --- | --- |
| ID | [Identifier](https://wiki.vg/Protocol#Identifier) | Require unique id. |
| Translate Key | String | |
| Key Code | Enum | [Key Code](/uTen2c/syringe/wiki/Key-Code) |

## Set Perspective

`syringe:perspective/set`

| Field Name | Field Type | Notes |
| --- | --- | --- |
| Perspective | Enum | see below |

Perspective:

| Value | Name |
| --- | --- |
| 0 | First Person |
| 1 | Third Person Back |
| 2 | Third Person Front |

## Lock Perspective

`syringe:perspective/lock`

| Field Name | Field Type | Notes |
| --- | --- | --- |
| Lock | Boolean | Whether to lock the perspective |

## Set Camera Direction

`syringe:camera/set_direction`

| Field Name | Field Type | Notes |
| --- | --- | --- |
| Relative | Boolean | Whether to change relatively |
| Yaw | Float |  |
| Pitch | Float |  |

## Zoom

`syringe:camera/zoom`

| Field Name | Field Type | Notes |
| --- | --- | --- |
| Fov Multiplier | Double | e.g. 0.5 means 2x zoom |

## Lock Camera

`syringe:camera/lock`

| Field Name | Field Type | Notes |
| --- | --- | --- |
| Lock | Boolean | Whether to lock the camera |

## Hide HUD

`syringe:hud/hide`

| Field Name | Field Type | Notes |
| --- | --- | --- |
| HUD Part Count | VarInt | Size of the following array. |
| HUD Parts | Array of [HUD Part](/uTen2c/syringe/wiki/HUD-Part) | An array of Hud part |

## Show HUD

`syringe:hud/show`

| Field Name | Field Type | Notes |
| --- | --- | --- |
| HUD Part Count | VarInt | Size of the following array. |
| HUD Parts | Array of [HUD Part](/uTen2c/syringe/wiki/HUD-Part) | An array of Hud part |

## Lock movement

`syringe:movement/lock`

| Field Name | Field Type | Notes |
| --- | --- | --- |
| Lock | Boolean | Whether to lock the movement |

# C2S

## Keybinding Pressed

`syringe:keybinding/pressed`

| Field Name | Field Type | Notes |
| --- | --- | --- |
| ID | [Identifier](https://wiki.vg/Protocol#Identifier) | ID when registering |

## Keybinding Released

`syringe:keybinding/released`

| Field Name | Field Type | Notes |
| --- | --- | --- |
| ID | [Identifier](https://wiki.vg/Protocol#Identifier) | ID when registering |
