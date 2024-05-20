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
- `"heartbeat"`

Note that when the orientation flips, each display node has to display a different image (e.g. the top left grid becomes the bottom right grid). Therefore, Display Node 1 subscribes to both `"img1"` and `"img9"` (and `"anim1"` and `"anim9"`), etc.

The format of the messages for each topic is described below.

| Topic | Description | Message Contents | Publisher | Subscriber |
| - | - | - | - | - |
| `"mode"` | Which display mode the Display Node should be set to. | `"0"` for "Display Off"<br />`"1"` for "Display Image"<br />`"2"` for "Display Animation"<br />`"3"` for "Display Distance" | GUI | Display Nodes |
| `"img{n}"` | Uncompressed binary image data for Display Node `{n}` to display an image. | Raw binary data in RGB-888 format for a 320x240 display. | GUI | Display Nodes |
| `"anim{n}"` | Uncompressed binary image data for Display Node `{n}` to display 1 frame of an animation. | The first byte of the message contains the frame number (0-5) for up to 6 frames. This is followed by raw binary data in RGB-888 format for a 320x240 display. | GUI | Display Nodes |
| `"distance"` | Ultrasonic distance measurement in metres | ASCII text representation of a decimal number | Ultrasonic Node | Display Nodes |
| `"orientation"` | Orientation of the display | `"0"` For normal "upright" orientation<br />`"1"` For "upside-down" orientation. | Ultrasonic Node | Display Nodes |
| `"heartbeat"` | Periodic 1-second update ticks | ASCII text representation of an integer number representing the tick number, which increments every second. | GUI | Display Nodes |

## Algorithm Schemes
Time synchronisation algorithms are used to ensure each screen in the multi-display is synchronised with each other. A `"heartbeat"` message is sent by the GUI every second, which is used to synchronise the clocks of each Display Node. A linear regression is used to find a correlation between the tick number being received and the M5Core2's system clock time. This linear regression helps smooth out any variation in transmission time of a `"hearbeat"` message, and allows you to more accurately predict when the next tick time will occur.

When displaying an animation, the current frame number is chosen to be the current tick number predicted from the linear regression (rounded down to the nearest integer) modulo the total number of frames (usually 6). This way, the animation frames are all kept in sync with each other.

The linear regression algorithm code used is shown below:
```c
static int linear_regression(size_t n, uint32_t x[], uint32_t y[], float *m, float *c)
{
    float sumx  = 0.0f;  // sum of x
    float sumx2 = 0.0f;  // sum of x**2
    float sumxy = 0.0f;  // sum of x * y
    float sumy  = 0.0f;  // sum of y
    float sumy2 = 0.0f;

    for (size_t i = 0; i < n; ++i) {
        sumx  += x[i];       
        sumx2 += x[i] * x[i];  
        sumxy += x[i] * y[i];
        sumy  += y[i];      
        sumy2 += y[i] * y[i];
    }

    float denom = n * sumx2 - sumx * sumx;
    if (denom == 0.f) {
        *m = 0.f;
        *c = 0.f;
        return 1;
    }

    *m = (n * sumxy - sumx * sumy) / denom;
    *c = (sumy * sumx2 - sumx * sumxy) / denom;

    return 0;
}
```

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
