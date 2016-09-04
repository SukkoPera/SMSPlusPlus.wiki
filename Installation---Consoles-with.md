If your console has a [315-5216 I/O Controller chip (IC4)](http://www.smspower.org/Development/IOCtrlPinouts#315-5216), use the following wiring:


| IC4 Pin # | Pad Port Pin # | Signal     | Wire Color | Inline resistor |
| --------- | -------------- | ---------- | ---------- | --------------- |
| 25        | 1              | Up         | Red        | No              |
| 26        | 2              | Down       | Gray       | No              |
| 27        | 3              | Left       | Gray       | No              |
| 28        | 4              | Right      | Gray       | No              |
| 29        | 6              | TL (B1)    | Gray       | No              |
| 30        | 9              | TR (B2)    | Gray       | Yes             |
| 31        | 7              | TH (Light) | Gray       | Yes             |

Also, the RESET OUT signal is on pin 22.