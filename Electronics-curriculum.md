# McGill-BattleBots-Club-Curriculum

## Target Audience
Most people who will attend the workshops will be beginners, but some will already have some experience with microcontrollers and robotics. Therefore, we should assume that we need to bring beginners up to level before being able to teach them with the rest of the members.

## 1. Intro. What is our process. Arduino -> why. Sensors and motors
Welcome to the BattleBots Club Workshops! My name is Matthias Arabian, the VP Electronics of the MBC. Today's workshop will be an overview of what we will be learning throughout the semester. <br/>
We aim to give you all the tools you need to create your own robots.  <br/>
### What is our process?
Use microcontrollers, such as the Arduino, to program machines with predictable behavior. <br/>
In other words, we will attempt to teach you how to create reliable and functional mechatronics.  <br/>
Most of our circuits will be quite simple, and can be created with hardwired electrical circuits.  <br/>
We will not focus on that because:
- It requires advanced circuit analysis, which is an advanced skill. We aim to be accessible to any student interested in robotics
- It is impractical for prototyping.
- It is difficult to maintain and improve such a circuit.

Instead, we will be teaching you how to use microcontrollers (specifically Arduinos) to emulate such circuits with software.
- allows for quick prototyping
- easy to share code with others
- lots of online resources. Easy to get started
- easier to learn programming than circuit analysis
- more scalable approach (easier to improve/change behavior without breaking everything)

### Sensors and Motors
Sensors are used to gather information about the environment. It is similar to a Getter function in object oriented programming.

All other peripherals are used to affect the environment.
- Motors lead to a change in position/speed/acceleration -> movement
- Transmitters lead to a broadcasting of information -> data transmission
- LEDs create visual cues 
- speakers broadcast sound
- etc...

## 2. Using Arduino: Electronic components. Resistors, capacitors, diodes, inductors
- Resistors, behavior, series and parallel combinations
- Capacitors, behavior, series and parallel combinations
- Inductors, behavior, series and parallel combinations
- Diodes, behavior, series and parallel combinations
- Combination of components?

###  Voltage, current, buck converters, etc...
- basics of electrical circuits
- V and I
- Ohms law
- Kirchhoff's laws
#### Power sources
- buck converters

### Reading datasheets to know the operating voltages, current draw, etc...
- Voltage drop
- Operating voltage
- Current draw
- Max current
- etc...

### Limitations of Arduino pins, what to do to get around them
- GPIO on Arduino output 5V -> most peripherals work at 3.3V
- Arduino has max current draw -> cannot drive motors directly
- Arduino specs in general?
- etc...

### Practice circuit design
- We give them a circuit and they try to analyze its behavior
- We give them a behavior and they try to create a circuit that behaves that way

## 3. Using Arduino: Intro to Arduino. Control one LED. LED matrix. Working with registers and large LED matrices
### Intro to Arduino IDE
#### Proprocessing
- Downloading drivers to allow arduino to be detected by computer
- How to select a board
- How to select a port
#### Coding
- Quick C refresher course (variables, preprocessors, control statements (if else, loops))
- purpose of setup() and loop() functions 
- How to structure code (general advice) <br/>
|Include libraries on top|Define constants after libraries|Initialize variables in setup if possible|

#### Coding practice
- Give them info about the LED (operating voltage)
- wait() function
- make them code for the LED to blink once every half second
- Make them write code to control 2 LEDs
- // 3 LEDs
- Remark that this is an inefficient way to control LEDs -> need n pins to control n LEDs
- **How can we control more LEDs than the number of pins on our Arduino?**
- **ALSO ARDUINO HAS MAX CURRENT DRAW**

### Shift registers and LED matrices
- Shift registers are very useful when you want to control many things with a small number of control pins (like on small microcontrollers like the Arduino)

#### What is a shift register
- How it works
- The 4 main different kinds: PIPO, PISO, SIPO, SISO
We will be using a SIPO shift register to control a matrix of LEDs

## 4. Using Arduino: Buttons. Event based programming. Interrupts -> when and why to use them?

## 5. Using Arduino: Button matrix. Resistors and analog inputs

## 6. Using Arduino: Communication. use NRF24 to control LED

## 7. Motos and motor shields

## 8. Final workshop: end of bot build
### Give general help to students as their work on the construction of their bot.