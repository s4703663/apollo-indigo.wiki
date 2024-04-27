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
A high-level Block diagram for all hardware components used and how they communicate with each other.

![BlockDiagram](https://github.com/s4703663/apollo-indigo/assets/53590780/b1ce595e-33e1-47d6-8f95-59ad93a4f0f1)

### Software Implementation
#### PC Software
The PC software will provide a graphical user interface to trigger the execution of code that communicates with the base node. User events such as clicking a dropdown item, intering text input, or selecting a file from a dialog box will trigger these events.

![FlowChart-PC](https://github.com/s4703663/apollo-indigo/assets/53590780/5b492cd6-b44e-45a5-80c5-25893d34b054)

#### Base Node (nRF52480DK)
a
#### Display Node (M5Core2)
a

## Sensor Integration

## Wireless Network Communication

## Algorithm Schemes

## DIKW Pyramid Abstration

## Equipment
* 9x M5Core2
* 1x NRF52840DK
* Sensor (tbd)

