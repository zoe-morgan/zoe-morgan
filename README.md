<h1 align="center">Halloween Rube Goldberg Machine</h1>

<p align="center">
  Candy Trap Stage · First-Year Design Cornerstone · Johns Hopkins University · October 2026
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Arduino-1f4e8c?style=flat-square" alt="Arduino">
  <img src="https://img.shields.io/badge/C%2B%2B-1f4e8c?style=flat-square" alt="C++">
  <img src="https://img.shields.io/badge/Ultrasonic_sensor-1f4e8c?style=flat-square" alt="Ultrasonic sensor">
  <img src="https://img.shields.io/badge/Servo-1f4e8c?style=flat-square" alt="Servo">
  <img src="https://img.shields.io/badge/Breadboarding-1f4e8c?style=flat-square" alt="Breadboarding">
  <img src="https://img.shields.io/badge/3--person_team-1f4e8c?style=flat-square" alt="3-person team">
</p>

<p align="center">
  <a href="#demo-videos"><b>Demo videos</b></a> ·
  <a href="https://www.tinkercad.com/things/emhQr02AgYW-rube-goldberg-prototype?sharecode=ed_ocub6zhkX9SMGyJWh_I9wnsQS0NANdK3wZF1LbwU"><b>Tinkercad simulation</b></a> ·
  <a href="rube_goldberg_prototype1/rube_goldberg_prototype1.ino"><b>Arduino code</b></a> ·
  <a href="https://zoe-morgan.github.io"><b>Portfolio</b></a>
</p>

<p align="center">
  <img src="media/finished-build.jpg" width="420" alt="Finished candy trap stage with the 3D-printed ball track">
</p>

The first of five stages in a Halloween-themed Rube Goldberg machine, built by a 3-person team for First-Year Design Cornerstone at Johns Hopkins University.

When someone reaches into our candy bucket, an ultrasonic sensor detects their hand. An LED and a buzzer activate, and a servo opens a barrier that releases a ball down a 3D-printed track into the next team's stage, starting the five-stage chain reaction.

**My role:** I designed, built, and programmed the electronic circuit controlling the candy trap, including the sensor, LED, buzzer, and servo.

## Demo Videos

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <a href="media/circuit-test.mp4"><img src="media/circuit-demo-thumb.jpg" width="300" alt="Play the circuit demonstration video"></a>
      <h3>Circuit Demonstration</h3>
      <p>The circuit in action: the sensor detects an approaching hand and activates the lights and alarm.</p>
    </td>
    <td width="50%" valign="top" align="center">
      <a href="media/full-machine-demo.mp4"><img src="media/full-machine-thumb.jpg" width="300" alt="Play the full machine video"></a>
      <h3>Full Rube Goldberg Machine</h3>
      <p>The complete five-stage machine, showing how each team's stage works together to produce the chain reaction.</p>
    </td>
  </tr>
</table>

## What It Does

1. A person reaches for the candy, and the ultrasonic sensor detects their hand.
2. The Arduino turns on the LED and sounds a 500 Hz buzzer tone.
3. A servo swings the barrier from 0° to 90°, releasing the ball.
4. The ball rolls down the 3D-printed switchback track and into the next team's stage, triggering the rest of the five-stage chain.
5. The stage fires only once per run, preventing a second hand from restarting it mid-chain. Press the Arduino's reset button to arm it again.

## Components

| Part | Qty | Arduino Pin | Purpose |
|---|---|---|---|
| Arduino Uno | 1 | N/A | Microcontroller running the sketch |
| Ultrasonic sensor | 1 | D2 | Sends a HIGH signal when it detects a hand |
| Green LED | 1 | D4 | Visual signal |
| 1 kΩ resistor | 1 | N/A | Limits LED current |
| Piezo buzzer | 1 | D5 | Sound cue |
| Micro servo motor (SG90) | 1 | D9 (PWM) | Opens the barrier |
| Breadboard and jumper wires | 1 set | N/A | Circuit connections, powered from the Arduino's 5V and GND |
| 3D-printed track, barrier, and coffin | N/A | N/A | Mechanical components designed and printed by a teammate |

## Circuit Design

The circuit connects an ultrasonic sensor, a servo, a green LED, and a piezo buzzer to an Arduino Uno. All components share the Arduino's 5V and GND through the breadboard rails, and each one uses a single digital pin: sensor on D2, LED on D4, buzzer on D5, and servo on D9 (a PWM pin).

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <img src="media/circuit.png" alt="Arduino circuit built in Tinkercad">
      <br><sub><b>Circuit layout</b> (Tinkercad model of the final circuit)</sub>
    </td>
    <td width="50%" valign="top" align="center">
      <img src="media/schematic.png" alt="Circuit schematic">
      <br><sub><b>Circuit schematic</b> · <a href="media/schematic.pdf">full PDF</a></sub>
    </td>
  </tr>
</table>

### Circuit Testing

The circuit was tested independently before being integrated into the physical Rube Goldberg machine.

<p align="center">
  <img src="media/circuit-test.jpg" width="260" alt="Circuit test on the bench">
</p>

## Arduino Code

The final Arduino sketch is in [`rube_goldberg_prototype1/rube_goldberg_prototype1.ino`](rube_goldberg_prototype1/rube_goldberg_prototype1.ino).

### How the Code Works

- **`setup()`** sets the pin modes, attaches the servo on pin 9, closes the barrier, turns the LED and buzzer off, and opens the Serial Monitor at 9600 baud.
- **`loop()`** reads the sensor on pin 2 on every pass. The first time it reads HIGH (a hand is detected), it sets a `triggered` flag so the sequence runs only once. It then turns on the LED, plays a 500 Hz tone for 300 ms, opens the barrier, waits 2 seconds for the ball to roll, and turns off the LED.
- Serial messages ("HAND DETECTED!", "Opening barrier...", "Balls released!") display each step for debugging.

## How to Run It

1. Download or clone this repository.
2. Open the Arduino sketch in the [Arduino IDE](https://www.arduino.cc/en/software). The Servo library is included.
3. Connect the circuit according to the layout and schematic above, or open the Tinkercad link and select **Start Simulation**.
4. Select **Tools → Board → Arduino Uno** and choose the appropriate port.
5. Click **Upload** to upload the sketch.
6. Open **Tools → Serial Monitor** and set the baud rate to 9600.
7. Trigger the sensor and observe the circuit's response.

## Design Changes & Challenges

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Dropped the Pulley</h3>
      <p>Our original design used a pulley to move the ball, but it was too complicated and would not fit on our board. We replaced it with a servo-driven barrier and a gravity-fed track.</p>
    </td>
    <td width="33%" valign="top">
      <h3>Testing Individual Components</h3>
      <p>I tested the sensor, LED, buzzer, and servo individually before combining them into the complete circuit, which made wiring problems easier to identify and fix.</p>
    </td>
    <td width="33%" valign="top">
      <h3>Circuit and Mechanical Integration</h3>
      <p>The circuit had to work with the physical mechanism and hand off reliably to the next team's stage, so we agreed early on where the sensor and servo would sit and how the ball would leave our stage.</p>
    </td>
  </tr>
</table>

## What I Learned

This was my first experience working with Arduino and building electronic circuits.

**Circuit design and electronics:** I learned how to build circuits on a breadboard, connect power and ground, assign Arduino pins, use resistors with LEDs, and integrate an ultrasonic sensor, an LED, a buzzer, and a servo motor.

**Programming and troubleshooting:** I learned how sensor readings can trigger a sequence of electronic and mechanical actions. When the circuit did not work immediately, I checked the wiring and tested each component separately to identify problems.

**Teamwork and communication:** My team divided the project into different responsibilities. I focused on the circuit and Arduino programming while coordinating with my teammates so the electronics worked with the mechanical design. We also communicated with the next team to make sure our stage transferred the ball properly.

**Future improvements:** If I completed this project again, I would communicate earlier about the exact requirements for connecting the electronic circuit to the physical mechanism.

This experience made me more comfortable working with electronics and showed me the importance of experimentation, troubleshooting, and adapting designs when the original approach does not work.

## Project Reflection

My individual reflection discusses learning Arduino, designing and troubleshooting the circuit, collaborating with my teammates, and applying these skills to my Computer and Electrical Engineering studies.

**[Read my project reflection (PDF)](docs/reflection.pdf)**

## Team

| Member | Role |
|---|---|
| **Zoe Morgan** | Designed, built, and programmed the electronic circuit |
| Teammate 2 | Designed and 3D-printed the track and props |
| Teammate 3 | Documented the design process and testing |

<p align="center">
  <sub>First-Year Design Cornerstone · Johns Hopkins University · Fall 2026</sub>
</p>

<p align="center">
  <b>Technologies &amp; Skills:</b> Arduino · C/C++ · Embedded Systems · Circuit Design · Sensor Integration · Prototyping · Hardware Troubleshooting · Team Collaboration
</p>
