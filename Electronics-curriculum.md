# McGill-BattleBots-Club-Curriculum

## Target Audience
Most people who will attend the workshops will be beginners, but some will already have some experience with microcontrollers and robotics. Therefore, we should assume that we need to bring beginners up to level before being able to teach them with the rest of the members.

## First tutorial will be an introductory course
1. What is a microcontroller?
2. Why use one? (Software makes it easier to change behavior of machine)
3. It is possible to hardwire logic without the need for a microcontroller
4. Sensors (getters)
5. Motors and other peripherals (setters)
6. Phys 142. How much do you remember? --> kirchoff's laws, ohm's law, resistors, capacitors, inductors


# TIMELINE DRAFT 1
1. Intro. What is our process. Arduino -> why. Sensors and motors
2. Using Arduino: LED programming (turn on and off)
3. Using Arduino: LED matrix
4. Using Arduino: Buttons. Event based programming. Interrupts -> when and why to use them?
5. Using Arduino: Button matrix. Resistors and analog inputs
6. Using Arduino: Communication. use NRF24 to control LED
7. Motos and motor shields
8. Final workshop: end of bot build

# TIMELINE DRAFT 2
1. **Intro. What is our process. Arduino -> why. Detectors (sensors) and Modifiers (LEDs, motors, etc)**
2. **Using Arduino: Electronic components. Resistors, capacitors, diodes, inductors**
3. Using Arduino: LED matrix
4. Using Arduino: Buttons. Event based programming. Interrupts -> when and why to use them?
5. Using Arduino: Button matrix. Resistors and analog inputs
6. Using Arduino: Communication. use NRF24 to control LED
7. Motos and motor shields
8. Final workshop: end of bot build

# TIMELINE DRAFT 3
1. Intro. What is our process. Arduino -> why. Sensors and motors
2. Using Arduino: Electronic components. Resistors, capacitors, diodes, inductors
3. Using Arduino: **Control one LED. LED matrix. Working with registers and large LED matrices** 
4. Using Arduino: Buttons. Event based programming. Interrupts -> when and why to use them?
5. Using Arduino: Button matrix. Resistors and analog inputs
6. Using Arduino: Communication. use NRF24 to control LED
7. Motos and motor shields
8. Final workshop: end of bot build

# TIMELINE DRAFT 4
1. Intro. What is our process. Arduino -> why. Sensors and motors
2. Using Arduino: Electronic components. Resistors, capacitors, diodes, inductors
3. Using Arduino: **Intro to Arduino.** Control one LED. LED matrix. Working with registers and large LED matrices
4. Using Arduino: Buttons. Event based programming. Interrupts -> when and why to use them?
5. Using Arduino: Button matrix. Resistors and analog inputs
6. Using Arduino: Communication. use NRF24 to control LED
7. Motos and motor shields
8. Final workshop: end of bot build


## 1. Intro. What is our process. Arduino -> why. Sensors and motors
Welcome to the BattleBots Club Workshops! My name is Matthias Arabian, the VP Electronics of the MBC. Today's workshop will be an overview of what we will be learning throughout the semester. <br/>
We aim to give you all the tools you need to create your own robots.  <br/>
### What is our process?
Use microcontrollers, such as the Arduino, to program machines with predictable behavior. <br/>
In other words, we will attempt to teach you how to create reliable and functional mechatronics.  <br/>
Most of our circuits will be quite simple, and can be created with hardwired electrical circuits.  <br/>
We will not focus on that because:
- It requires circuit analysis, which is an advanced skill. We aim to be accessible to any student interested in robotics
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
- Arduino has max current draw -> cannot drive motors directily
- Arduino specs in general?
- etc...
## 3. Using Arduino: Intro to Arduino. Control one LED. LED matrix. Working with registers and large LED matrices
## 4. Using Arduino: Buttons. Event based programming. Interrupts -> when and why to use them?
## 5. Using Arduino: Button matrix. Resistors and analog inputs
## 6. Using Arduino: Communication. use NRF24 to control LED
## 7. Motos and motor shields
## 8. Final workshop: end of bot build