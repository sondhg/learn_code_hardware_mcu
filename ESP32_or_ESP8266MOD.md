# ESP32 for beginner

Follow this tutorial: https://youtu.be/tc3Qnf79Ny8?si=n_yPIp_MP9urXart

Because I have ESP8266MOD instead of ESP32, a few steps must be done differently:

- At 10:46 timestamp, type `ESP8266` and select something like `Espressif8266-ESP12E`

## Troubleshoot

Read the warnings shown in terminal first to see if an official fix is provided.

If you see permission denied error when uploading code to the board, follow the instructions here:
https://docs.platformio.org/en/latest/core/installation/udev-rules.html

```shell
curl -fsSL https://raw.githubusercontent.com/platformio/platformio-core/develop/platformio/assets/system/99-platformio-udev.rules | sudo tee /etc/udev/rules.d/99-platformio-udev.rules
sudo udevadm control --reload
sudo udevadm trigger
```
