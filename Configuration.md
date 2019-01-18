## Configuration methods

### Filesystem

The main method of configuring room-assistant is by making a copy of the `config/default.json` file and naming it `local.json`. The `default.json` should not be edited directly as these changes will be overwritten on an update.

```
cp config/default.json config/local.json
nano config/local.json
```

All options are stored within these configuration files. They are sorted by components and already set to sensible defaults.

### Environment variables

You can also use environment variables to configure room-assistant, which would be a good choice for Docker containers. The variables are named similar to the JSON structure of the filesystem configuration, e.g. `MQTT_USERNAME`. The names and required values are listed in the examples below. 
Alternatively you may also provide a complete configuration JSON in the `NODE_CONFIG` variable.

## Settings

### General

The general options can be found at the root of the configuration object. They configure the overall behavior of the application.

| **Variable**  | **Data type** | **Default**    | **Explanation**                                                                                                           |
|---------------|---------------|----------------|---------------------------------------------------------------------------------------------------------------------------|
| services      | array         | `[]`           | List of the components to be loaded, service IDs to enter here can be found below                                         |
| room          | string        | `default-room` | Room name of this instance, which will be used by Home Assistant to categorize the data                                   |
| autoDiscovery | boolean       | `true`         | Whether [auto discovery](https://www.home-assistant.io/docs/mqtt/discovery/) data should be sent to Home Assistant or not |

**Example local.json**

```json
{
  "services": ["mqtt", "ble", "shell"],
  "room": "example-room",
  "autoDiscovery": true
}
```

**Example docker-compose.yml**

```yaml
room-assistant:
  environment:
    SERVICES: 'mqtt,ble,shell'
    ROOM: 'example-room'
    AUTO_DISCOVERY: true
```

**Example Home Assistant Configuration**

To use auto discovery you need to also turn it on in the Home Assistant configuration.

```yaml
mqtt:
  discovery: true
```

### Console

**Service ID:** console

The console service prints out any data that is found to the console. It is great for testing and debugging your setup.

### MQTT

**Service ID:** mqtt

The MQTT service publishes the data to an MQTT instance, where it can be found by other tools like Home Assistant. If you do not already have a server running you can simply use the [embedded broker in Home Assistant](https://www.home-assistant.io/docs/mqtt/broker#embedded-broker).

It is recommended, but not required, to create a new user for each room/instance.

| **Variable**       | **Data type** | **Default**        | **Explanation**                                                                                                    |
|--------------------|---------------|--------------------|--------------------------------------------------------------------------------------------------------------------|
| url                | URL           | `mqtt://localhost` | URL of your MQTT server, starting with one of the following protocols: mqtt, mqtts, tcp, tls, ws, wss              |
| username           | string        |                    | Login username                                                                                                     |
| password           | string        |                    | Login password                                                                                                     |
| rejectUnauthorized | boolean       | `true`             | Whether certificates should be checked for secure connections - set to `false` when using self-signed certificates |

**Example local.json**

```json
{
  "mqtt": {
    "url": "mqtt://localhost",
    "username": "exampleuser",
    "password": "securepass",
    "rejectUnauthorized": true
  }
}
```

**Example docker-compose.yml**

```yaml
room-assistant:
  environment:
    MQTT_URL: 'mqtt://mqtt'
    MQTT_USERNAME: 'exampleuser'
    MQTT_PASSWORD: 'securepass'
    MQTT_REJECT_UNAUTHORIZED: true
```

### Bluetooth Low Energy / iBeacon

**Service ID:** ble

The Bluetooth Low Energy service scans for advertisement packages that other devices, like iBeacons or Bluetooth tags intended for keeping track of item positions. A list of definitely supported USB adapters is maintained [here](https://github.com/noble/noble/wiki/Compatible-Devices), but almost everything supported by your system should also work for room-assistant.

You can use any of the plenty different Bluetooth tag, smart armband or iBeacon products out there - as long as they send out a constant id. An example would be the [RadBeacon Dot](https://store.radiusnetworks.com/collections/all/products/radbeacon-dot) or the [iB001W](https://www.beaconzone.co.uk/iB001W?search=iB001W). A search on Google or your preferred hardware provider should yield plenty other results.

An estimated distance in meters is given back with each discovery, due to many influencing factors this is not an exact measurement however. iBeacons will generally see notably more accurate results. To avoid reporting too much noise this component smoothes distance data using a [Kalman filter](https://en.wikipedia.org/wiki/Kalman_filter).

Make sure you have the additional Bluetooth packages installed as mentioned in the [requirements](https://github.com/mKeRix/room-assistant#requirements).

To run room-assistant without root/sudo you need to give node Bluetooth scanning permissions on your system:

```bash
sudo setcap cap_net_raw+eip $(eval readlink -f `which node`)
```

To use this service in a Docker container you have to run it in `host` network mode as shown in the example docker-compose.yml.

| **Variable**    | **Data type** | **Default**     | **Explanation**                                                                                                                                                                                                 |
|-----------------|---------------|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| channel         | string        | `room_presence` | Channel that beacon data of all rooms is collected in                                                                                                                                                           |
| useAddress      | boolean       | `false`         | Publish Bluetooth MAC address instead of UUID if found, may be useful if the UUID is observed to be inconsistent                                                                                                |
| whitelist       | array         | `[]`            | Whitelist of Bluetooth IDs/MACs which may be published, an empty list disabled this mechanism and lets all data be published                                                                                    |
| whitelistRegex  | boolean       | `false`         | Whether the whitelist should be considered as regex patterns or not                                                                                                                                             |
| txPowerOverride | object        | `{}`            | [Measured power](https://community.estimote.com/hc/en-us/articles/201636913-What-are-Broadcasting-Power-RSSI-and-other-characteristics-of-a-beacon-s-signal-) to be used for distance calculation of a given ID |
| maxDistance     | float         | `0`             | Maximum estimated (not smoothed) distance in meters which may be published                                                                                                                                      |
| updateFrequency | int           | `0`             | Seconds that the service should wait between publishing found events for each device, `0` disables the throttling                                                                                               |
| processIBeacon  | boolean       | `true`          | Process additionally iBeacon data if available, affects ID and distance estimation                                                                                                                              |
| onlyIBeacon     | boolean       | `false`         | Only allow iBeacons to be published                                                                                                                                                                             |
| majorMask       | hex           | `0xFFFF`        | Filter out bits of the major id to make dynamic values with encoded information consistent for filtering, see [#20](https://github.com/mKeRix/room-assistant/pull/20)                                           |
| minorMask       | hex           | `0xFFFF`        | Filter out bits of the minor id to make dynamic values with encoded information consistent for filtering, see [#20](https://github.com/mKeRix/room-assistant/pull/20)                                           |

**Example local.json**

```json
{
  "ble": {
    "channel": "room_presence",
    "useAddress": false,
    "whitelist": ["bttagid1", "ibeaconid-major-minor"],
    "whitelistRegex": false,
    "txPowerOverride": { "bttagid1": -80 },
    "maxDistance": 10,
    "updateFrequency": 0,
    "processIBeacon": true,
    "onlyIBeacon": false,
    "majorMask": "0xFFFF",
    "minorMask": "0xFFFF"
  }
}
```

**Example docker-compose.yml**

```yaml
room-assistant:
  network_mode: host
  environment:
    BLE_CHANNEL: 'room_presence'
    BLE_USE_ADDRESS: false
    BLE_WHITELIST: '["id1", "id2", "tag-[1-9]"]'
    BLE_WHITELIST_REGEX: true
    BLE_TX_POWER_OVERRIDE: '{ "tag-2": -59 }'
    BLE_MAX_DISTANCE: 10
    BLE_UPDATE_FREQUENCY: 0
    BLE_PROCESS_IBEACON: true
    BLE_ONLY_IBEACON: false
    BLE_MAJOR_MASK: '0xFFFF'
    BLE_MINOR_MASK: '0xFFFF'
```

**Example Home Assistant Configuration**

```yaml
sensor:
  - platform: mqtt_room
    device_id: exampleuuid-major-minor
    away_timeout: 30
    name: 'Example iBeacon'
```

### Omron D6T Sensors

**Service ID:** d6t

_This component does not work on Raspberry Pi devices! You need to use a board that properly implements the I2C Repeated Start function, for example BeagleBone devices. If you want to use this on HassIO please open a ticket._

_Also note that the D6T-8L-09 is not yet supported._

The [Omron D6T](https://omronfs.omron.com/en_US/ecb/products/pdf/en-d6t.pdf) line of sensors measures thermal data in front of its lens and can be used to detect human presence, even when stationary.

Try adapting the threshold value to get optimal results for your room. You can set `onlyChanges` to `false` for testing, so that you can see all raw data from the sensor. From that you can infer a sensible value.

| **Variable**    | **Data type** | **Default**     | **Explanation**                                                                                                    |
|-----------------|---------------|-----------------|--------------------------------------------------------------------------------------------------------------------|
| channel         | string        | `d6t`           | Channel that the updates will be posted in                                                                         |
| type            | string        | `D6T_44L_06`    | D6T model type of your sensor, has to be one of the following: `D6T_44L_06`, `D6T_8L_06`, `D6T_1A_01`, `D6T_1A_02` |
| interval        | int           | `500`           | Interval in milliseconds that the sensor will be checked at                                                        |
| threshold       | float         | `21`            | Temperature threshold in degrees Celsius after which the room is considered occupied                               |
| onlyChanges     | boolean       | `true`          | Whether the sensor data should only be sent on a change of presence or every time                                  |
| retain          | boolean       | `true`          | Whether the last dataset should stay pinned on MQTT or not                                                         |
| discoveryType   | string        | `binary_sensor` | Home Assistant sensor type                                                                                         |
| discoveryConfig | object        | `{ ... }`       | Home Assistant configuration for the sensor without `platform` and `state_topic`                                   |

**Example local.json**

```json
{
  "d6t": {
    "channel": "d6t",
    "type": "D6T_44L_06",
    "interval": 500,
    "threshold": 20.5,
    "onlyChanges": true,
    "retain": true,
    "discoveryType": "binary_sensor",
    "discoveryConfig": {
      "name": "D6T Default",
      "payload_on": true,
      "payload_off": false,
      "device_class": "motion",
      "value_template": "{{ value_json.value }}"
    }
  }
}
```

**Example docker-compose.yml**

```yaml
room-assistant:
  devices:
    - /dev/i2c-0:/dev/i2c-0
  environment:
    D6T_CHANNEL: d6t
    D6T_TYPE: D6T_44L_06
    D6T_INTERVAL: 500
    D6T_THRESHOLD: 20.5
    D6T_ONLY_CHANGES: true
    D6T_RETAIN: true
    D6T_DISCOVERY_TYPE: binary_sensor
    D6T_DISCOVERY_CONFIG: >
      {
        "name": "D6T Default",
        "payload_on": true,
        "payload_off": false,
        "device_class": "motion",
        "value_template": "{{ value_json.value }}"
      }
```

**Example Home Assistant Configuration**

Only needed if auto discovery is off.

```yaml
binary_sensor:
  - platform: mqtt
    state_topic: 'd6t/example-room'
    name: 'Example D6T'
    payload_on: true
    payload_off: false
    device_class: 'motion'
    value_template: '{{ value_json.value }}'
```

### GPIO

**Service ID:** gpio

The GPIO component monitors changes on the GPIO pins of Linux boards like the Raspberry Pi, C.H.I.P. or BeagleBone. Using this component you could for example integrate DIY motion sensors in all of your rooms. You can define multiple pins to be monitored.

The user running room-assistant needs to have access to the pins. In Raspbian this is granted by adding the user to the `gpio` group:

```bash
sudo adduser $USER gpio
```

Under Docker you need to map your `/sys` directory into the container as shown in the example down below.

| **Variable**    | **Data type** | **Default** | **Explanation**                                                                  |
|-----------------|---------------|-------------|----------------------------------------------------------------------------------|
| channel         | string        |             | Channel that the updates will be posted in                                       |
| pin             | int           |             | BCM PIN number of your board which you want to monitor                           |
| retain          | boolean       | `false`     | Whether the last dataset should stay pinned on MQTT or not                       |
| discoveryType   | string        |             | Home Assistant sensor type                                                       |
| discoveryConfig | object        |             | Home Assistant configuration for the sensor without `platform` and `state_topic` |

**Example local.json**

```json
{
  "gpio": [
    {
      "channel": "example-sensor",
      "pin": 4,
      "retain": true,
      "discoveryType": "binary_sensor",
      "discoveryConfig": {
        "name": "Motion Sensor",
        "payload_on": 1,
        "payload_off": 0,
        "device_class": "motion",
        "value_template": "{{ value_json.value }}"
      }
    }
  ]
}
```

**Example docker-compose.yml**

```yaml
room-assistant:
  volumes:
    - /sys:/sys
  environment:
    GPIO_PINS: >
      [
        {
          "channel": "example-sensor",
          "pin": 4,
          "retain": true,
          "discoveryType": "binary_sensor",
          "discoveryConfig": {
            "name": "Motion Sensor",
            "payload_on": 1,
            "payload_off": 0,
            "device_class": "motion",
            "value_template": "{{ value_json.value }}"
          }
        }
      ]
```

**Example Home Assistant Configuration**

Only needed if auto discovery is off.

```yaml
binary_sensor:
  - platform: mqtt
    state_topic: 'example-sensor/example-room'
    name: 'Example Sensor'
    payload_on: 1
    payload_off: 0
    device_class: 'motion'
    value_template: '{{ value_json.value }}'
```

### Shell

**Service ID:** shell

The shell service executes any given shell command on a schedule and publishes the parsed stdout output. You can define multiple commands to be run.

| **Variable**    | **Data type** | **Default** | **Explanation**                                                                                      |
|-----------------|---------------|-------------|------------------------------------------------------------------------------------------------------|
| channel         | string        |             | Channel that the updates will be posted in                                                           |
| command         | string        |             | Shell command to be executed                                                                         |
| cron            | cron pattern  |             | [Cron pattern](https://crontab.guru) with up to 6 `*`, max frequency of once per second              |
| regexp          | regex pattern | `(.*)`      | [Javascript Regex pattern](https://regex101.com) which matches the desired output in the first group |
| number          | boolean       | `false`     | Whether the output should be converted to a number or not                                            |
| retain          | boolean       | `false`     | Whether the last dataset should stay pinned on MQTT or not                                           |
| discoveryType   | string        |             | Home Assistant sensor type                                                                           |
| discoveryConfig | object        |             | Home Assistant configuration for the sensor without `platform` and `state_topic`                     |

**Example local.json**

```json
{
  "shell": [
    {
      "channel": "example-script",
      "command": "echo abc",
      "cron": "*/30 * * * * *",
      "regexp": "(.*)",
      "number": false,
      "retain": true,
      "discoveryType": "sensor",
      "discoveryConfig": {
        "name": "Abc Sensor",
        "unit_of_measurement": "unit",
        "value_template": "{{ value_json.value }}"
      }
    }
  ]
}
```

**Example docker-compose.yml**

```yaml
room-assistant:
  environment:
    SHELL_COMMANDS: >
      [
        {
          "channel": "example-script",
          "command": "echo abc",
          "cron": "*/30 * * * * *",
          "regexp": "(.*)",
          "number": false,
          "retain": true,
          "discoveryType": "sensor",
          "discoveryConfig": {
            "name": "Abc Sensor",
            "unit_of_measurement": "unit",
            "value_template": "{{ value_json.value }}"
          }
        }
      ]
```

**Example Home Assistant Configuration**

Only needed if auto discovery is off.

```yaml
sensor:
  - platform: mqtt
    state_topic: 'example-script/example-room'
    name: 'Example Script'
    unit_of_measurement: 'example unit'
    value_template: '{{ value_json.value }}'
```

### Prometheus

**Service ID:** prometheus

The [Prometheus](https://prometheus.io) service lets you monitor room-assistant easily. Currently only generic Node process statistics are published, this is however intended to be extended at some point.

| **Variable** | **Data type** | **Default** | **Explanation**                             |
|--------------|---------------|-------------|---------------------------------------------|
| port         | port          | `3030`      | Port that the metrics server will listen on |

**Example local.json**

```json
{
  "prometheus": {
    "port": "3030"
  }
}
```

**Example docker-compose.yml**

```yaml
room-assistant:
  ports:
    - '3030:3030'
  environment:
    PROMETHEUS_PORT: 3030
```

**Example Prometheus Configuration**

To configure your Prometheus installation to grab the data you can add the following to its configuration:
¡
```yaml
scrape_configs:
  - job_name: 'RoomAssistant'
    static_configs:
      - targets:
        - '192.168.10.100:3030'
        - '192.168.10.101:3030'
```