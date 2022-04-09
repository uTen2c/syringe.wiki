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

# C2S

## Keybinding Pressed

`syringe:keybinding/pressed`

| Field Name | Field Type | Notes |
| --- | --- | --- |
| ID | Identifier | |

## Keybinding Released

`syringe:keybinding/released`

| Field Name | Field Type | Notes |
| --- | --- | --- |
| ID | Identifier | |
