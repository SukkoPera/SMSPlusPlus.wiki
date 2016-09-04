IC BD M4Jr.2M is a revision of the Master System 2 board featuring the [315-5216 I/O Controller chip (IC4)](http://www.smspower.org/Development/IOCtrlPinouts#315-5216) (which is hidden under the Arduino Nano used for this mod).

[[pics/ic_bd_m4jr_2m.png]]

Use the following wiring with this board:

| IC4 Pin # | Pad Port Pin # | Signal     | Wire Color | Inline resistor |
| --------- | -------------- | ---------- | ---------- | --------------- |
| 25        | 1              | Up         | Blue       | No              |
| 26        | 2              | Down       | Purple     | No              |
| 27        | 3              | Left       | Orange     | No              |
| 28        | 4              | Right      | Red        | No              |
| 29        | 6              | TL (B1)    | Yellow     | No              |
| 30        | 9              | TR (B2)    | Green      | Yes             |
| 31        | 7              | TH (Light) | Brown      | Yes             |

Also, the RESET OUT signal is on pin 22.

[[pics/io_chip_5216.png]]

_(All pictures contributed by ASSEMblerGames Forum member MoockyLoock - Thanks!)_