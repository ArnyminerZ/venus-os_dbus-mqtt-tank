# Changelog

## v1.0.0
* Initial release as dbus-mqtt-tank, adapted from [mr-manuel/venus-os_dbus-mqtt-battery](https://github.com/mr-manuel/venus-os_dbus-mqtt-battery)
* Added: Tank driver for Venus OS exposing `com.victronenergy.tank` service on D-Bus
* Added: Support for all Victron tank parameters: Level, Remaining, Capacity, FluidType, Status, Temperature, RawValue, RawValueEmpty, RawValueFull, Standard, Shape
* Added: Alarm support for Low and High tank level alarms
* Added: Automatic calculation of `Remaining` from `Capacity` and `Level` when not provided
* Added: Automatic calculation of `Capacity` from `Remaining` and `Level` when not provided
* Added: Support for all 12 Victron fluid types (Fuel, Fresh water, Waste water, Live well, Oil, Black water, Gasoline, Diesel, LPG, LNG, Hydraulic oil, Raw water)
* Added: TLS support for MQTT connections
* Added: Authentication support for MQTT connections
* Added: Configurable timeout, device name and device instance in `config.ini`
* Added: Multiple instance support
