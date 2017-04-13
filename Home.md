# ehcontrol3 2016.4
ESP8266-based Home automation solution

*Warning: Stable release is recommended for production use.*

*Note: As firmware rewrites configuration files when saving parameters all formatting You've made manualy may be lost.*

### What's new and fixed in 2016.4
*Some parameters previousely unused now is implemented. Please inspect config files before updating.*
* I2C GPIO extension support
* LCD output configuration via lcd.xml
* Heater temperature web-control implementation
* Heater control functon improvments
* Enable/disable required features via config
* Moved some previousely precompiled parameters to config files
* Fixed board hang on reboot

### What's going to be in 2017.1
* Interrupt-driven Inputs processing
* Ability to disable network activity LED
* Startup procedure refactoring
* Configuration files processing refactoring
* Heater control additional settings
* Simple thermostat implementation
* Using ADXL345 Accelerometer as control interface
* Counter and frequency-meter
* WS2812 light control `EXPERIMANTAL`
