## PC Software
Basic layout of GUI is programmed (with image widgets and buttons). See `GUI` directory
.
GUI has full base functionality including selecting image / animation from the local PC, and a send button to publish the respective data over MQTT. The software processes the images and animations by extracting a user input number of frames (default 6 frames if not specified), then resizes these images to the correct ratio of the full 3x3 display (960 x 720 pixels). The image is then split into 9 equal grids (320 x 240) then converts to a byte array of RGB data which is used to send over MQTT.

The GUI also allows the display mode to be selected using a drop down menu. When in the distance mode, the GUI receives data subscribed over the topic "distance" and creates an image containing received distance data to be sent back to the displays.

## Display Node (M5Core2)
Test code for displaying images on the M5Core2 compiles and flashes correctly. See `DisplayNode/mycode/apps/display` directory.

The initial plan was to use Bluetooth (e.g. a Bluetooth mesh network) for all communication between the Display Nodes. However, due to the complexity of the Bluetooth protocols, a decision was made to pivot to using MQTT over WiFi instead.

### WiFi
Getting WiFi to work with the Zephyr APIs was incredibly challenging, however. Zephyr provides an entire network stack for ease of use with TCP sockets, but this abstraction unfortunately hides away everything WiFi specific. The key sample to use was found in an obscure location: `zephyr/samples/mgmt/updatehub/`, which demonstrates how to set the WiFi SSID and PSK for connection.

### Image Display
The Zephyr API for displaying images to the screen was relatively straightforward to use. Unfortunately, there was not enough internal RAM on the M5Core2's ESP32 chip to store an entire image to display. Fortunately, the M5Core2 has an external RAM chip with 8MB storage that can be used. However, using this external RAM proved difficult.

Firstly, configuring Zephyr to use this external RAM was not easy as the configuration options needed to be set are not at all well documented. The final configuration options that I found to work are:
```
CONFIG_ESP_SPIRAM=y
CONFIG_SPIRAM_TYPE_ESPPSRAM64=y
CONFIG_ESP_SPIRAM_HEAP_SIZE=4194304
CONFIG_ESP_HEAP_MIN_EXTRAM_THRESHOLD=2048
```

The `2048` minimum threashold provided means that any call to `k_malloc` for a size greater than 2048 bytes will allocate memory on the external RAM chip.

Although the external RAM is 8MB in size, for some reason, Zephyr can only allocate up to 4MB of memory using `k_malloc`. If you try to allocate more, you won't just get a `NULL` returned from the allocation, Zephyr will instead give you a hardware fault that halts the entire program!

Adding more problems - if you try to display an image directly from the external RAM, the image does not display correctly. This is most likely because it cannot read from the external RAM quickly enough. Therefore, before displaying an image, it must be copied to internal RAM first. Because internal RAM does not have enough space for an entire image, I decided to display the image in 3 segments, copying from external RAM 1/3 of an image at a time and then displaying it in rapid succession.

### Orientation reversal
Getting the multi-display to reverse orientation is more challenging than you might think. Each grid cell cannot simply flip its own image, since the grid cell's appparent position to the view changes (e.g. the top-left grid cell will become the bottom-right grid cell when upside-down). Therefore, each Display Node needs to store 2 images (except for the centre grid cell, which will always be in the centre). This means storing double the amount of image data and double the amount of animation frame data. When a new orientation is received, the display needs to be refreshed with the correct image and the correct orientation. There is enough memory to store an image (with 2 orientations) plus a 6-frame animation (with 2 orientations), for a grand total of 14 images/frames stored in external RAM.

## Ultrasonic Node (M5Core2)
Begun writing test code for calculating distance using the ultrasonic sensor - code in progress. See `DisplayNode/mycode/apps/test/distance` directory.

The final implementation of the code for the ultrasonic sensor is done using Zephyr's sensor driver API. The code for it is found under `/DisplayNode/mycode/drivers/sensor/hc_sr04/`. This allows ultrasonic sensor measurements to be taken using the Zephyr's generic `sensor_sample_fetch()` and `sensor_channel_get()` sensor API functions for the `SENSOR_CHAN_DISTANCE` channel.