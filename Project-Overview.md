# Apollo-Indigo
### Cu.1: Synchronised Multi-Display with 9 M5Core2 Devices Connected via MQTT (Wifi Protocol)

## Project Description
A panel of 9 M5Core2 devices are arranged in a 3x3 grid to produce a single, synchronised display for images and animations. Each M5Core2 acts as a "Display Node", and uses the MQTT protocol to receive image display data from a Graphical user interface (GUI). The GUI software is created for the PC to allow a user to select an image or animation (GIF) file to be displayed. The software dissects this image into a 3x3 grid before sending each grid cell to the corresponding Display Node.

Additionally, one Display Node also acts as an "Ultrasonic Node", connected to an ultrasonic sensor. This measures the distance of an object or person in front of the multi-display, and publishes this information to MQTT for each DisplayNode to show. The GUI allows 4 different user specified options for the multi-display:
* Display image
* Display animation file
* Display distance measurement
* Display nothing (black screen)

The Ultrasonic Node also makes use of the onboard accelerometer to determine its orientation, which it publishes to MQTT. Each Display Node checks for this orientation message and will display an upside-down image if the orientation reverses. Otherwise, it displays a right-side up image.

The Display Nodes are programmed with Zephyr RTOS. Time syncrhonisation algorithms are used to keep the Display Nodes in sync.

## Key Performance Indications (KPIs)
1. A single synchronised image can be displayed across the 9 M5Core2 displays
2. Allows user to choose custom animation (.gif file) to display using a graphical user interface
3. Images chosen to be displayed are sent wirelessly to the 9 M5Core2 displays
4. Can sense proximity of viewer and display the distance
5. Can sense orientation of display
6. Display becomes blank when lain flat
7. Display reverses orientation when upside down (to display an upright image to the viewer)

## System Overview
### Hardware Architecture
A high-level Block diagram for all hardware components used and how they communicate with each other. Note that Display Node 1 doubles as the Ultrasonic Node.

![FinalBlockDiagram](https://github.com/s4703663/apollo-indigo/assets/53590780/3d4564ef-22cc-4e08-8002-a6566a0a9b35)

The MQTT broker runs on the Personal Computer, so messages published from the Ultrasonic Node to the "distance" and "orientation" topics are first transmitted to the broker, which distributes these messages to all the subscribed Display Nodes.

### Software Implementation
Software Flow Chart Legend

![FlowChart-legend](https://github.com/s4703663/apollo-indigo/assets/53590780/158b40e2-4464-4b6a-82f4-f38590e8db8f)

#### PC Software
The PC software provides a graphical user interface to trigger the execution of code that communicates with the display nodes. User events such as clicking a dropdown item, entering text input, or selecting a file from a dialog box triggers changing display modes or updating image (or animation) data.

![FinalFlowChart-PC](https://github.com/s4703663/apollo-indigo/assets/53590780/3915b357-18f7-4eba-adb7-e71474759bbc)

#### Display Node (M5Core2)
Each Display Node waits for messages from the GUI, and displays image and animation data that it receives.

![FinalFlowChart-DisplayNode](https://github.com/s4703663/apollo-indigo/assets/53590780/477835a6-5773-4ec1-b3c1-f84f1c627216)

Display Node 1 (the Ultrasonic Node) has an additional thread running to calculate distance from the ultrasonic sensor and relay this back to the GUI.

![FlowChart-DisplayNodeThread](https://github.com/s4703663/apollo-indigo/assets/53590780/a7b78665-cad1-4b34-8a4d-a30c4960c877)

## Sensor Integration
The sensors used are:
* Ultrasonic sensor (externally attached to Ultrasonic Node M5Core2)
* Accelerometer (onboard Ultrasonic Node M5Core2)

### Ultrasonic Sensor
The ultrasonic sensor is connected to the Ultrasonic Node (M5Core2) via the JST connector (pins 32 and 33). Pin 33 is used for the trigger and pin 32 is used for the echo response. The time measured between these two digital pulses can be used to calculate distance.

The ultrasonic sensor is mounted to the panel that holds all 9 M5Core2 devices in places, pointing in the same direction as the screens.

### Accelerometer
The M5Core2's onboard accelerometer can be used to determine its orientation from the acceleration due to Earth's gravity. This produces acceleration data in 3 channels for the x, y and z axes, which represents an acceleration vector in 3D space. This cartesian coordinates for this vector can be converted to spherical coordinates to determine orientation.

## Wireless Network Communication
MQTT messaging is used for all communication between the Personal Computer and each M5Core2. The topics used are:
- `"mode"`
- `"img{n}"`, where `{n}` is the Display Node number (1 through 9)
- `"anim{n}"`, where `{n}` is the Display Node number (1 through 9)
- `"distance"`
- `"orientation"`

Note that when the orientation flips, each display node has to display a different image (e.g. the top left grid becomes the bottom right grid). Therefore, Display Node 1 subscribes to both `"img1"` and `"img9"` (and `"anim1"` and `"anim9"`), etc.

The format of the messages for each topic is described below.

| Topic | Description | Message Contents |
| - | - | - |
| `"mode"` | Which display mode the Display Node should be set to. | `"0"` for "Display Off"<br />`"1"` for "Display Image"<br />`"2"` for "Display Animation"<br />`"3"` for "Display Distance" |
| `"img{n}"` | Uncompressed binary image data for Display Node `{n}` to display an image. | Raw binary data in RGB-888 format for a 320x240 display. |
| `"anim{n}"` | Uncompressed binary image data for Display Node `{n}` to display 1 frame of an animation. | The first byte of the message contains the frame number (0-5) for up to 6 frames. This is followed by raw binary data in RGB-888 format for a 320x240 display. |
| `"distance"` | Ultrasonic distance measurement in metres | ASCII text representation of a decimal number |
| `"orientation"` | Orientation of the display | `"0"` For normal "upright" orientation<br />`"1"` For "upside-down" orientation. |

The communication scheme used between the PC and Base Node is defined by our custom Hardware Controller Interface (HCI).
| Preamble | Type | Length | Data field |
| - | - | - | - |
| 8 bits | 8 bits | 32 bits | (arbitrary) |
| `0xFF` | (See table below) | 0 -- (2^32 - 1) | Depends on message type |

The specific message types that can be sent using this HCI are found below:
| Section | Start byte | Type | Length | Data Field | Stop byte |
| - | - | - | - | - | - |
| Length | 8 bits | 8 bits | 32 bits | (arbitrary byte length) | 8 bits |
| Description | `0xFF` | Unique message type identifier | Byte length of data field | Arbitrary data, specific to each message type | `0xFE` |
| "Set Display Mode" message | `0xFF` | `0x01` | `1` | `0` = "Display Off", `1` = "Display Image", `2` = "Display Distance" | `0xFE` |
| "Set Image" message | `0xFF` | `0x02` | `2 073 600` | Raw image data for 9 screens, each 320x240 px, with 24 bit colour | `0xFE` |

All Bluetooth communication will make use of a mesh network topology.  This allows arbitrary messages to be sent as part of the "access layer payload".  The Bluetooth mesh architecture is built on top of Bluetooth Low Energy, depicted in the diagram below:

![image](https://github.com/s4703663/apollo-indigo/assets/53590780/24003f3b-433d-4be5-9cc6-fe184027a946)

(from https://novelbits.io/bluetooth-mesh-networking-the-ultimate-guide/)

The structure of a message within this "access layer payload" is defined below.
| Message Type | Sequence Number | Data |
| - | - | - |
| 2 bits | 6 bits | Up to 14 bytes |

The specific message types that can be sent with the above message scheme are found below:

| Section | Message Type | Sequence Number | Data |
| - | - | - | - |
| Length | 2 bits | 6 bits | Up to 14 bytes |
| Description | Unique message type identifier | Incrementing sequence number used for packet reconstruction | Arbitrary data, specific to eahc message type |
| "Set Display Mode" message | `0b01` | `0` | Single byte:<br /> `0` = "Display Off", `1` = "Display Image", `2` = "Display Distance" |
| "Set Image" message | `0b10` | `0` -- `63` | 14 bytes containing the image data segment (zero padded at end if necessary) |
| "Distance" message | `0b11` | `0` | 4 bytes:<br />32-bit floating point number for distance (in metres) |

The length is not required to be sent as this can be encoded in the message type.  E.g. For sending image messages, the full 14 bytes will always be used for the data section.  For sending ultrasonic distance, the length will always be 4 bytes (32 bit floating point value).  The data size is limited to 14 bytes since BLE mesh networks have a maximum payload of 15 bytes.  Large images are segmented into 14-byte chunks (zero padded at the end for the last chunk), and sent as individual packets.  The sequence number is incremented for each subsequent packet sent to help with reconstructing the packets on the other side in the correct order.

| Topic | Publisher | Subscriber | use |
| - | - | - | - |
| imgx | GUI | M5Core2 | where x corresponds to a number 1 - 9 for the array of displays |
| distance | GUI, M5Core2 | M5Core2, GUI | when ultrasonic data is received from the M5Core2, the GUI creates an image and publishes back |
| mode | GUI | M5Core2 | publishes a user specified mode (0 display off, 1 display image, 2 display animation, 3 display distance) |
| heartbeat | GUI | M5Core2 | periodically publishes a count up number every second |

## Algorithm Schemes
Time synchronisation algorithms are used to ensure each screen in the multi-display is synchronised with each other.

## DIKW Pyramid Abstration
#### Data
* Image / animations (.gif files)
* Distance measurements (ultrasonic sensor)
* Orientation measurements (accelerometer)
* Time synchronisation data 
#### Information
* Image breakdown into 3x3 grid
* Distance data translated text
* Orientation data used to adjust displayed image orientation
* GUI to select display image
* Programming framework and tools (Zephyr RTOS)
#### Knowledge
* Interpretation of ultrasonic sensor data into distance and text
* Interpretation of accelerometer data into orientation
* Integration of hardware components (M5Core2, Ultrasonic Sensor)
#### Wisdom
* Incorporation of sensors for real-time readings and updates
* Optimisation of data tranmission protocols for efficient wireless communication
* Effective system design for seamless synchronisation
* Effective GUI design for selection of display image and mode

![image](https://github.com/s4703663/apollo-indigo/assets/142983300/d217008a-9be5-4f32-8de2-a979a0c0a82b)

## Equipment
* 9x M5Core2
* 1x HC-SR04 Ultrasonic Sensor


***
