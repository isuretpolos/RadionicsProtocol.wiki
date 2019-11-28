Because Arduino or other embedded hardware does not have enough memory, it would be best to avoid any overhead in the data structure. Using bitmask operators or enumerations could provide a good solution for reducing data transfer amount.

= Commands =
== Commands towards the Radionics Device ==

| Command  | Int Value |
|--------- |-----------|
| commands | 0         |
| analyze  | 1         |
| broadcast <rate/signature>| 2         |
| broadcast pattern <red,10Hz,10sec,green,20Hz,15sec,blue,4Hz,20sec>|3|
| reset    | 4         |
| grounding| 5         |

=== commands ===
"commands" list all available commands, plus all extra commands which are not part of the default list. The list provides the name and the integer value.