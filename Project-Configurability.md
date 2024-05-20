## Display Node Configurations
All code for the M5Core2 (Ultrasonic Node and Display Nodes) is written with configurability in mind. Each Display Node requires a slightly different configuration, so a configuration overlay file has been created for each Display Node. When building the firmware with Zephyr's `west` tool, this additional overlay file can be specified using the `-DEXTRA_CONF_FILE=xxxxx.conf` command line argument.

Additionally, because Display Node 1 doubles as the Ultrasonic Node, the additional configurations required for this node are found in the `overlay-display1.conf` file. This node also uses the accelerometer, which is on the M5Stack-Core2 base shield. When building, Zephyr requires that this shield is specified by using the `-DSHIELD=m5stack_core2_ext` command line argument. Therefore, the build command for each M5Core2 is as follows

| Node | Build Command |
| - | - |
| Display Node 1<br />Ultrasonic Node | `west build -b m5stack_core2 apps/display -DSHIELD=m5stack_core2_ext -DEXTRA_CONF_FILE=overlay-display1.conf -p auto` |
| Display Node 2 | `west build -b m5stack_core2 apps/display -DEXTRA_CONF_FILE=overlay-display2.conf -p auto` |
| Display Node 3 | `west build -b m5stack_core2 apps/display -DEXTRA_CONF_FILE=overlay-display3.conf -p auto` |
| Display Node 4 | `west build -b m5stack_core2 apps/display -DEXTRA_CONF_FILE=overlay-display4.conf -p auto` |
| Display Node 5 | `west build -b m5stack_core2 apps/display -DEXTRA_CONF_FILE=overlay-display5.conf -p auto` |
| Display Node 6 | `west build -b m5stack_core2 apps/display -DEXTRA_CONF_FILE=overlay-display6.conf -p auto` |
| Display Node 7 | `west build -b m5stack_core2 apps/display -DEXTRA_CONF_FILE=overlay-display7.conf -p auto` |
| Display Node 8 | `west build -b m5stack_core2 apps/display -DEXTRA_CONF_FILE=overlay-display8.conf -p auto` |
| Display Node 9 | `west build -b m5stack_core2 apps/display -DEXTRA_CONF_FILE=overlay-display9.conf -p auto` |

## Other Configurations
There are 3 other newly defined `Kconfig` options for this project:
- `CONFIG_WIFI_SSID`
- `CONFIG_WIFI_PSK`
- `CONFIG_MQTT_BROKER_ADDRESS`

All 3 configurations take strings and are set in the main `prj.conf` file. If a different WiFi Network is used, the SSID and PSK will need to be updated, along with the MQTT broker address (IP address).

## Source Code
All source code is found under `/DisplayNode/mycode/apps/display/`.