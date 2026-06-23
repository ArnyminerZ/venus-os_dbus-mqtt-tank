# dbus-mqtt-tank - Emulates a tank sensor from MQTT data

> **Heavily inspired by [mr-manuel/venus-os_dbus-mqtt-battery](https://github.com/mr-manuel/venus-os_dbus-mqtt-battery)**. Most of the driver structure, installation scripts and overall architecture are directly derived from that project. Many thanks to mr-manuel for the excellent work.

## Index

1. [Disclaimer](#disclaimer)
1. [Purpose](#purpose)
1. [Config](#config)
1. [JSON structure](#json-structure)
1. [Fluid types](#fluid-types)
1. [Install / Update](#install--update)
1. [Uninstall](#uninstall)
1. [Restart](#restart)
1. [Debugging](#debugging)
1. [Compatibility](#compatibility)


## Disclaimer

I wrote this script for myself. I'm not responsible if you damage something using my script.


## Purpose

The script emulates a tank sensor in Venus OS. It reads tank data published as a JSON payload on an MQTT topic and exposes it on the D-Bus as `com.victronenergy.tank.mqtt_tank_<instance>`.

This allows any device (ESP32, Raspberry Pi, Node-RED flow, etc.) that can publish MQTT messages to appear as a fully functional tank sensor in the Venus OS GUI and VRM portal — including level percentage, remaining volume, fluid type, alarms, and more.


## Config

Copy or rename `config.sample.ini` to `config.ini` inside the `dbus-mqtt-tank` folder and edit it to match your setup.

| Key | Default | Description |
|-----|---------|-------------|
| `logging` | `WARNING` | Log level: `ERROR`, `WARNING`, `INFO`, or `DEBUG` |
| `device_name` | `MQTT Tank` | Name shown in the Venus OS GUI |
| `device_instance` | `100` | VRM device instance number (must be unique per tank) |
| `timeout` | `60` | Seconds of silence before the driver disconnects; `0` disables |
| `broker_address` | *(required)* | IP address or hostname of the MQTT broker |
| `broker_port` | `1883` | MQTT broker port (`8883` for TLS) |
| `tls_enabled` | — | Set to `1` to enable TLS |
| `tls_path_to_ca` | — | Path to CA certificate file |
| `tls_insecure` | — | Set to `1` to skip hostname verification |
| `username` | — | MQTT username |
| `password` | — | MQTT password |
| `topic` | `home/tank` | MQTT topic to subscribe to |


## JSON structure

### Minimum required to start the driver

```json
{
    "Level": 75,
    "FluidType": 1
}
```

`Level` is the fill percentage (0–100). `FluidType` is an integer identifying the fluid — see [Fluid types](#fluid-types) below.

### Full structure (with descriptions)

```json
{
    "Level": 75,           --> Percent (0-100) - current fill level of the tank

    "Remaining": 0.075,    --> Cubic meters (m³) - remaining volume
                                If omitted and Capacity is provided, calculated as Capacity × Level / 100

    "Capacity": 0.1,       --> Cubic meters (m³) - total tank capacity
                                If omitted and Remaining + Level are provided, calculated as Remaining / (Level / 100)

    "FluidType": 1,        --> Integer - type of fluid in the tank (see Fluid types table below)

    "Status": 0,           --> Integer - sensor status
                                0 = Ok
                                1 = Disconnected
                                2 = Short circuited
                                3 = Unknown

    "Temperature": 23.5,   --> Celsius - fluid temperature (if sensor supports it)

    "RawValue": 512,       --> Integer - raw ADC or sensor value
    "RawValueEmpty": 0,    --> Integer - raw sensor value when tank is empty
    "RawValueFull": 1024,  --> Integer - raw sensor value when tank is full

    "Standard": 0,         --> Integer - measurement standard
                                0 = European
                                1 = American

    "Shape": 0,            --> Integer - tank shape for volume interpolation
                                0 = Cubic / Irregular
                                1 = Vertical cylindrical
                                2 = Oval

    "Alarms": {
        "Low": 0,          --> Integer - 0 = None; 1 = Warning; 2 = Alarm
        "High": 0          --> Integer - 0 = None; 1 = Warning; 2 = Alarm
    }
}
```

### Calculated values

The driver automatically calculates missing values when enough data is present:

| Missing field | Required fields | Calculation |
|---------------|----------------|-------------|
| `Remaining` | `Capacity` + `Level` | `Capacity × Level / 100` |
| `Capacity` | `Remaining` + `Level` (≠ 0) | `Remaining / (Level / 100)` |


## Fluid types

| Value | Fluid |
|-------|-------|
| `0` | Fuel |
| `1` | Fresh water |
| `2` | Waste water |
| `3` | Live well |
| `4` | Oil |
| `5` | Black water (sewage) |
| `6` | Gasoline |
| `7` | Diesel |
| `8` | LPG |
| `9` | LNG |
| `10` | Hydraulic oil |
| `11` | Raw water |


## Install / Update

1. Log in to your Venus OS device via SSH. See [Venus OS: Root Access](https://www.victronenergy.com/live/ccgx:root_access#root_access) for details.
2. Run the download script:

    ```bash
    wget -O /tmp/download_dbus-mqtt-tank.sh https://raw.githubusercontent.com/arnyminerz/venus-os_dbus-mqtt-tank/master/download.sh

    bash /tmp/download_dbus-mqtt-tank.sh
    ```

3. Select the version to install and press **Enter**.
4. Press **Enter** for a single instance. To run multiple tanks simultaneously, enter a number (e.g. `2`) and press **Enter**.

    - Pressing Enter or entering `1` installs to `/data/etc/dbus-mqtt-tank`.
    - Entering `2` installs to `/data/etc/dbus-mqtt-tank-2`.

### Extra steps for first installation

5. Edit the config file:

    ```bash
    nano /data/etc/dbus-mqtt-tank/config.ini
    ```

6. Install the driver as a service:

    ```bash
    bash /data/etc/dbus-mqtt-tank/install.sh
    ```

    The daemon-tools should start the service automatically within seconds.


## Uninstall

```bash
bash /data/etc/dbus-mqtt-tank/uninstall.sh
```

For a second instance:

```bash
bash /data/etc/dbus-mqtt-tank-2/uninstall.sh
```


## Restart

```bash
bash /data/etc/dbus-mqtt-tank/restart.sh
```

For a second instance:

```bash
bash /data/etc/dbus-mqtt-tank-2/restart.sh
```


## Debugging

Check the service logs:

```bash
tail -n 100 -F /data/log/dbus-mqtt-tank/current | tai64nlocal
```

For a second instance:

```bash
tail -n 100 -F /data/log/dbus-mqtt-tank-2/current | tai64nlocal
```

Check service status:

```bash
svstat /service/dbus-mqtt-tank
```

This outputs something like `/service/dbus-mqtt-tank: up (pid 5845) 185 seconds`. If the seconds are consistently under 5, the service is crashing and being restarted.

To increase verbosity, set `logging = DEBUG` in `config.ini` and restart the driver.

If the script stops with `dbus.exceptions.NameExistsException: Bus name already exists: com.victronenergy.tank.mqtt_tank_100`, another instance is already using that bus name. Make sure each instance has a unique `device_instance` in its `config.ini`.


## Compatibility

This software supports the latest three stable versions of Venus OS. It may also work on older versions, but this is not guaranteed.
