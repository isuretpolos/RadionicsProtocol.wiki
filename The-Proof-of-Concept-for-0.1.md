Because Arduino or other embedded hardware does not have enough memory, it would be best to avoid any overhead in the data structure. Using bitmask operators or enumerations could provide a good solution for reducing data transfer amount.

# Abstraction and Modularization

The protocol helps to program abstractions for APIs and libraries, which can be embedded in diverse applications.

## Example Raspberry Pi

... WIP ...

# Commands

## Commands towards the Radionics Device

| Command  | Int Value |
|--------- |-----------|
| commands | 0         |
| analyze  | 1         |
| broadcast| 2         |
| broadcast pattern|3  |
| reset    | 4         |
| grounding| 5         |
| trng     | 6         |
| clear    | 7         |

### commands

"commands" list all available commands, plus all extra commands which are not part of the default list. The list provides the name and the integer value.

### analyze

"analyze" is a request for analyzing. Embedded device cannot use great amount of data, full rate lists, but they can scan with the help of an array of integers. Example on your PC you have a software which use the RadionicsProtocol (RP) and there is a list of 1000 rates. You can send the analyze request to the device "1 1000", which means "analyze from 1 to 1000". The result could be for example 733 and the software on your PC looks for the 733th row and displays the rate or remedy name.

### broadcast

<rate/signature>

### broadcast pattern

<red,10Hz,10sec,green,20Hz,15sec,blue,4Hz,20sec>

### reset

Most embedded devices have a reset switch, which could be triggered remotely by the software.

### grounding

Dedicated grounding function. Could be replaced with broadcasting a special rate(s).

### trng

Sends back TRNG data to the PC.

### clear

UV light is used in the older versions of the AetherOne with Arduino. This dedicated function signals the clearing process.