# Apollo-Indigo
### Cu.1: Synchronised Multi-Display with 9 M5Core2 Devices Connected via Bluetooth

## Project Description
A panel of 9 M5Core2 devices are arranged in a 3x3 grid to produce a single, synchronised display for images and animations. Each M5Core2 acts as a "Display Node", and uses Bluetooth to receive image display data from the nRF52840DK board, which acts as the "Base Node". The Base Node receives image data from a PC connected via USB, and dissects this image into a 3x3 grid before sending each grid cell to the corresponding Display Node. Graphical user interface (GUI) software is created for the PC to allow a user to select an image or animation (GIF) file to be displayed.

Additionally, one Display Node also acts as an "Ultrasonic Node", connected to an ultrasonic sensor. This measures the distance of an object or person in front of the multi-display, and relays this information back to the Base Node via Bluetooth. The Base Node creates an image containing this distance as text to be dissected and sent to each Display Node like any other image. The GUI allows 3 different options for the multi-display:
* Display image/animation file
* Display distance measurement
* Display nothing (black screen)

Each Display Node also makes use of the onboard accelerometer to determine its orientation. The multi-display should only be on if it is in an upright orientation. If it is lying flat, then the display turns off. If the display is upside down, the image will be flipped to compensate accordingly.

The Display Nodes and Base Node are programmed with Zephyr RTOS. Time syncrhonisation is used for the displays.

## Key Performance Indications (KPIs)
1. A single synchronised image can be displayed across the 9 M5Core2 displays
2. Allows user to choose custom animation (.gif file) to display using a graphical user interface
3. Images chosen to be displayed are sent wirelessly to the 9 M5Core2 displays (using bluetooth)
4. Can sense proximity of viewer and display the distance
5. Can sense orientation of display
6. Display becomes blank when lain flat
7. Display reverses orientation when upside down (to display an upright image to the viewer)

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
The sensors used are:
* Ultrasonic sensor (externally attached to Ultrasonic Node M5Core2)
* Accelerometer (onboard each Display Node M5Core2)

### Ultrasonic Sensor
The ultrasonic sensor is connected to an Ultrasonic Node via ...

### Accelerometer
The M5Core2's onboard accelerometer can be used to determine its orientation from the acceleration due to Earth's gravity. ...

## Wireless Network Communication
...

## Algorithm Schemes

## DIKW Pyramid Abstration
#### Data
* Image / animations (.gif files)
* Distance measurements (ultrasonic sensor)
* Orientation measurements (accelerometer)
* Bluetooth data to communicate between base node and display nodes
* Time synchronisation data for display coordination
#### Information
* Image breakdown into 3x3 grid
* Distance data translated text for display
* Orientation data used to adjust displayed image orientation
* GUI to select display image
* Programming framework and tools (Zephyr RTOS)
#### Knowledge
* 
* Interpretation of ultrasonic sensor data into distance and text
* Interpretation of accelerometer data into orientation
* Knowldege of how orientation affects display behaviour
* Integration of hardware components (nrf52840DK, M5Core2, Ultrasonic Sensor)

#### Wisdom
* Incorporation of sensors for real-time readings and updates
* Optimisation of data tranmission protocols for efficient wireless communication
* Effective system design for seamless synchronisation and functionality
* Effective GUI design for intuitive interaction and selection of display image

## Equipment
* 9x M5Core2
* 1x NRF52840DK
* 1x HC-SR04 Ultrasonic Sensor

