## Project Description
* upload gif animations from computer
* react to proximity sensor - change display to e.g. "warning too close"
* accelerometer sensor for orientation - upright = display on, lying flat = display off
* time synchronisation for the displays

## Key Performance Indications (KPIs)
1. A single synchronised image can be displayed across the 9 M5Core2 displays
2. Allows user to choose custom animation (.gif file) to display using a graphical user interface
3. Images chosen to be displayed are sent wirelessly to the 9 M5Core2 displays (using bluetooth)
4. Can sense orientation of display and power off when required
5. Can sense proximity of viewer to change the display shown
6. Allows user to configure the behaviour of the display when orientation and proximity changes

## System Overview
### Hardware Architecture
A high-level Block diagram for all hardware components used and how they communicate with each other. Note that Display Node 1 doubles as the Ultrasonic Node.

![BlockDiagram](https://github.com/s4703663/apollo-indigo/assets/53590780/b1ce595e-33e1-47d6-8f95-59ad93a4f0f1)

### Software Implementation
Software Flow Chart Legend

![FlowChart-legend](https://github.com/s4703663/apollo-indigo/assets/53590780/158b40e2-4464-4b6a-82f4-f38590e8db8f)

#### PC Software
The PC software will provide a graphical user interface to trigger the execution of code that communicates with the base node. User events such as clicking a dropdown item, intering text input, or selecting a file from a dialog box will trigger these events.

![FlowChart-PC](https://github.com/s4703663/apollo-indigo/assets/53590780/5b492cd6-b44e-45a5-80c5-25893d34b054)

#### Base Node (nRF52480DK)
The Base Node's main thread checks for messages from the PC, processes them, and relays them to the Display nodes.

![FlowChart-BaseNode](https://github.com/s4703663/apollo-indigo/assets/53590780/0285e2a6-3c8a-48e2-a826-07a2550c1f33)

The base node has a second thread to check for distance values from the Ultrasonic Node. This gets transformed into an image containing the distance as text.

![FlowChart-BaseNodeThread](https://github.com/s4703663/apollo-indigo/assets/53590780/c5b10a97-7764-4d04-a403-e1f66c2ecf88)

#### Display Node (M5Core2)
Each Display Node waits for messages from the Base Node and displays image data that it receives.

![FlowChart-DisplayNode](https://github.com/s4703663/apollo-indigo/assets/53590780/8cf8f2a1-93c0-4d84-92d0-30eb7807bf88)

Display Node 1 (the Ultrasonic Node) has a second thread running to calculate distance from the ultrasonic sensor and relay this back to the Base Node.

![FlowChart-DisplayNodeThread](https://github.com/s4703663/apollo-indigo/assets/53590780/7f811c42-46ab-4cb7-be5d-4cd403c55834)

## Sensor Integration

## Wireless Network Communication

## Algorithm Schemes

## DIKW Pyramid Abstration

## Equipment
* 9x M5Core2
* 1x NRF52840DK
* Sensor (tbd)

