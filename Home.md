Disable on oldconfig to avoid build errors:  
Currently all rt56* things  
`CONFIG_SENSORS_LTR558` (the lightsensor is cm3218)  
`CONFIG_TEGRA_XUSB_PLATFORM` (there is no usb3 on the device)

Devices we need:
* ar0833 <- Sensor Back
* ad5816 <- Focus Back
* a1040 <- Sensor Front
* lm356x <- torch
* max17048 <- fuel gauge
* bq24160 <- Battery Charger Driver
* ft5x06 <- touchscreen
* ?ina230 <-POWER MONITOR SENSOR DRIVER
* MPU6500 <- Sensor Hub
* lp855x <- Backlight
* es305 <- voice processing
* BCM43241 <- Wlan Chip
