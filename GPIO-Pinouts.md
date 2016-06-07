The Acorn Tube interface comprises the following 15 signals:
- D[7:0]
- A[2:0]
- nRST
- nTUBE
- RnW
- 2MHZe (aka Phi2)

Note, A[6:3] and nIRQ are left unconnected on virtually all Co Processors.

Our goals when choosing a GPIO pinout were to:
- support older Pi's with a 26-pin GPIO header
- support newer Pi's with a 40-pin GPIO header
- allow the same physical level shifter to be used for both
- map the data bus onto consecutive GPIO pins (so formatting the data is more efficient)

The result was the following:

| Name  | Tube Pin | Wire Colour | GPIO Pin | GPIO Pin Name                       |
|-------|----------|-------------|----------|-------------------------------------|
|    A6 | Pin 40   |             |          | not connected                       |
|    A5 | Pin 38   |             |          | not connected                       |
|    A4 | Pin 36   |             |          | not connected                       |
|    A3 | Pin 34   |             |          | not connected                       |
|    A2 | Pin 32   | Green       | Pin 5    | GPIO1  (GPIO3 on later models)      |
|    A1 | Pin 30   | Blue        | Pin 3    | GPIO0  (GPIO2 on later models)      |
|    A0 | Pin 28   | Purple      | Pin 13   | GPIO21 (GPIO27 on later models)     |
|    D7 | Pin 26   | Grey        | Pin 22   | GPIO25                              |
|    D6 | Pin 24   | White       | Pin 18   | GPIO24                              |
|    D5 | Pin 22   | Black       | Pin 16   | GPIO23                              |
|    D4 | Pin 20   | Brown       | Pin 15   | GPIO22                              |
|    D3 | Pin 18   | Red         | Pin 23   | GPIO11                              |
|    D2 | Pin 16   | Orange      | Pin 19   | GPIO10                              |
|    D1 | Pin 14   | Yellow      | Pin 21   | GPIO9                               |
|    D0 | Pin 12   | Green       | Pin 24   | GPIO8                               |
|  nRST | Pin 10   | Blue        | Pin 7    | GPIO4                               |
| nTUBE | Pin 8    | Purple      | Pin 11   | GPIO17                              | 
|  nIRQ | Pin 6    |             |          | not connected                       |
|  Phi2 | Pin 4    | Grey        | Pin 26   | GPIO7                               |
|   RnW | Pin 2    | White       | Pin 12   | GPIO18                              |
|   GND | Pin 1    | Black       | Pin 25   | GND                                 |
|       |          | White       | Pin 1    | 3V3                                 |

