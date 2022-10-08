# Luca’s Trumpet  
 
This adapted trumpet project uses fast servos (typically used for RC model helicopter tail rotors and RC model car steering) to push the valves on the trumpet.  These servos are lighter and use much less power than solenoids. 

Because we had several On Track Academy students working with the Adafruit Circuit Playground Express (CPX) board in MakeCode, we used that board, along with a Crickit, for this project. 

https://www.adafruit.com/product/3333 Circuit Playground Express 

https://www.adafruit.com/product/3093 Crickit for Circuit Playground Express 

https://learn.adafruit.com/adafruit-circuit-playground-express/what-is-makecode MakeCode for CPX

Robin Amend https://amendmusiccenter.com/assistive-technologies/ built the first joystick-adapted euphonium in 1999, for a middle-school student in Mead, WA. 

In the 2018-2019 school year, at NEWTech Skill Center in Spokane, we adapted another euphonium, for a student in Indiana. The original adapted euphonium (and adapted trumpet) used the four switches on a "joyswitch" (an arcade-style joystick that has 8 possible positions around a center all-OFF position) for the musician to control the valves. In the 2019-2020 school year, we built an adapted trumpet for Luca. 

Because Luca preferred to use foot switches instead of a joystick, his Dad modified the original controller to use four ‘stomp’ foot switches (usually used on guitar effects boxes). 

## System Software Design 
 
What states does the system need to have?  

For input states, the code will read the state (ON or OFF) of the four ‘stomp’ foot switches. With 4 switches, there are 16 possible combinations. We’ll call our switches “Switch1”, “Switch2”, “Switch3”, and “Switch4”. 

For output states, we have 3 valves on the trumpet, usually called "1", "2", and "3". With three valves, there are 8 possible combinations. Each of the valve combinations in the trumpet fingering chart can be used to play more than one note, thanks to the amazing physics of brass instrument harmonics, and skilled lip buzzing and lip placements ("embouchure"): https://www.northernbeachesbrass.com/fingering/ . 

Why do we need 4 switches? Why not just have a switch for each valve? Because we only have 2 feet, we can push only 2 switches at a time. That would prevent us from activating the valve combination 1,2,3 (all valves down). So, we’re using the 4th switch to activate valve 1 and valve 3 together. 

We'll make a lookup table (LUT) array to map our input states (switches) to our output states (valve positions). The array will have 16 rows. The index into the array will be a number that we calculate from the 4 switch inputs (each switch can be 1 for ON or 0 for OFF). 
 
This table is set up so that Switch 1 maps to Valve 1, Switch 2 maps to Valve 2, Switch 3 maps to Valve 3, and Switch 4 maps to Valve 1 and Valve 3 (so that you can get all 3 valves down with only 2 feet!). We calculate the index into the table as the input binary switch state:  

index = (Switch4 * 8) + (Switch3 * 4) + (Switch2 * 2) + (Switch1 *1) 

For the LUT, we calculate the output binary valve state in a similar way: 

valveState = (Valve3 * 4) + (Valve2 * 2) + (Valve1 * 1) 

| Switch4 | Switch3 | Switch2 | Switch1 | Index(dec) | Valve3 | Valve2 | Valve1 | valveState(dec) |
| ------: | ------: | ------: | ------: | ---------: | -----: | -----: | -----: | --------------: |
|       0 |       0 |       0 |       0 |          0 |      0 |      0 |      0 |               0 |
|       0 |       0 |       0 |       1 |          1 |      0 |      0 |      1 |               1 |
|       0 |       0 |       1 |       0 |          2 |      0 |      1 |      0 |               2 |
|       0 |       0 |       1 |       1 |          3 |      0 |      1 |      1 |               3 |
|       0 |       1 |       0 |       0 |          4 |      1 |      0 |      0 |               4 |
|       0 |       1 |       0 |       1 |          5 |      1 |      0 |      1 |               5 |
|       0 |       1 |       1 |       0 |          6 |      1 |      1 |      0 |               6 |
|       0 |       1 |       1 |       1 |          7 |      1 |      1 |      1 |               7 |
|       1 |       0 |       0 |       0 |          8 |      1 |      0 |      1 |               5 |
|       1 |       0 |       0 |       1 |          9 |      1 |      0 |      1 |               5 |
|       1 |       0 |       1 |       0 |         10 |      1 |      1 |      1 |               7 |
|       1 |       0 |       1 |       1 |         11 |      1 |      1 |      1 |               7 |
|       1 |       1 |       0 |       0 |         12 |      1 |      0 |      1 |               5 |
|       1 |       1 |       0 |       1 |         13 |      1 |      0 |      1 |               5 |
|       1 |       1 |       1 |       0 |         14 |      1 |      1 |      1 |               7 |
|       1 |       1 |       1 |       1 |         15 |      1 |      1 |      1 |               7 |


So the valve lookup table (valveLUT) looks like this: 

0, 1, 2, 3, 4, 5, 6, 7, 5, 5, 7, 7, 5, 5, 7, 7 

Having the table already pre-calculated and initialized like this keeps the program logic clear and easy to code. 

## MakeCode Javascript  

https://makecode.com/_7XP2f8hHJMYo 

 
// Luca's Trumpet - 4 Stomp Switch Version

let index = 0 

let valveState = 0 

let valveLUT = [0, 1, 2, 3, 4, 5, 6, 7, 5, 5, 7, 7, 5, 5, 7, 7] 

light.setAll(0xffffff) 

light.showAnimation(light.rainbowAnimation, 2000) // do a little lightshow to prove you're alive

light.setAll(0x000000) 

// start looping: read from 4 switches and calculate an binary index to be used to look up a binary valveState from the valveLUT table
forever(function () { 

index = 0 

if (!(crickit.signal1.digitalRead())) { // active low from the the crickit digital IO

index = index + 1 

} 

if (!(crickit.signal2.digitalRead())) { 

index = index + 2 

} 

if (!(crickit.signal3.digitalRead())) { 

index = index + 4 

} 

if (!(crickit.signal4.digitalRead())) { 

index = index + 8 

} 

valveState = valveLUT[index] 

// Set the individual valve servos based on the looked-up valveState from the look-up table valveLUT.
// Note that this bitwise AND operator ‘&’ is not yet available in the block view.
// These individual servo "angles" are tweaked so that up position is just above touching the valve button.

if (valveState & 1) { 

crickit.servo1.setAngle(5) // go to down position

light.setPixelColor(0, 0xffff00) // turn on its CPX neopixel 

} else { 

crickit.servo1.setAngle(55) // go to up position

light.setPixelColor(0, 0x000000) // turn off its CPX neopixel

} 

if (valveState & 2) { 

crickit.servo2.setAngle(5) 

light.setPixelColor(1, 0xffff00) 

} else { 

crickit.servo2.setAngle(55) 

light.setPixelColor(1, 0x000000) 

} 

if (valveState & 4) { 

crickit.servo3.setAngle(65) // servo3 is mounted flipped, so it has to rotate the other direction for UP and DOWN

light.setPixelColor(2, 0xffff00) 

} else { 

crickit.servo3.setAngle(11) 

light.setPixelColor(2, 0x000000) 

} 

}) 



 

 

 

## Servo Connector RJ45 Pinout

| Pin | Color | Description |
| :-- | :---- | :---------- |
| 1   | white/orange | GND |
| 2   | orange | Servo1 sgnal |
| 3   | white/green | GND |
| 4   | blue | Servo3 signal |
| 5   | white/blue | GND |
| 6   | green | Servo2 signal |
| 7   | brown & white/brown | +5V |
| 8   | brown | +5V |

