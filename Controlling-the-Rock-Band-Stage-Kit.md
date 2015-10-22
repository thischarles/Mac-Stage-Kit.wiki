# Controlling the Rock Band Stage Kit

The Xbox 360 console communicates with the Rock Band Stage Kit the same way the console communicates with an Xbox 360 controller. There are signals sent via USB. Specifically, the Rock Band Stage Kit is controlled using the same signals that are sent to an Xbox 360 controller's force feedback motors.

To keep it simple, I send my signals using a character array that holds 8 elements. Each character is 8 bits. The pattern in hex works out to be like this:

`0x00, 0x08, 0x00, LIGHT, COLOR, 0x00, 0x00, 0x00`

where LIGHT is the bits to control the LED pattern and COLOR is the bits to control the color of the LED. The first four bits apply to the LEDs on the left while the right bits apply to the LEDs on the right.

In place of COLOR, use the values to change colors:

`Red: 1000 (0x8)`

`Orange: 0110 (0x6)`

`Green: 0100 (0x4)`

`Blue: 0010 (0x2)`

`Off: 1111 (0xf)`

The physical LED pattern is like this:

For red and green:
	L8	R1
>L4			R2
L2			R4
	L1	R8

For orange and blue:
 		R1
 	L8		R2
 L4				R4
 	L2		R8
 		L1

To turn on individual LED's, replace LIGHT with these:

` 1000 (0x8) turns on LED 8.`

` 0100 (0x4) turns on LED 4.`

` 0010 (0x2) turns on LED 2.`

` 0001 (0x1) turns on LED 1.`

If you want to turn on LED's simultaneously, you make the bits true. So, if you wanted to turn on LED 8 and 4, you'd send 1100, or 0x0c in hex. Since we're sending characters of 8 bits, each string of 4 bits on the left control the left LED's (the ones labeled L above), and each string of 4 bits on the right control the right LED's (the ones labeled R above).

So, for example, if you want to the left 2 LED to be blue and right 4 LED to be red, you'd send the pattern:

`0x00, 0x08, 0x00, **0x24**, **0x28**, 0x00, 0x00, 0x00`

(So in bits, it would be 0010 0100 for the LED's and 0010 1000 for the colors.)