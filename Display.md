MARIE.js has a 15-bit RGB 16x16 display as output, which can be accessed by clicking on "Display" tab on the right side. This allows you to draw pixels to screen using assembly code.

The display reads from the last 256 memory cells, that is between addresses 0xF00 and 0xFFF inclusive. Each memory cell reads 5 bits for each colour channel, with the most significant bit unused.

| Unused | Red | Green | Blue |
| ------------- | ------------- | ------------- | ---- |
| 1 bit (most significant bit) | 5 bits | 5 bits | 5 bits (least significant bits) |
