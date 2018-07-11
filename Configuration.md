## Configuration methods

### Filesystem

The main method of configuring room-assistant is by making a copy of the `config/default.json` file and naming it `local.json`. The `default.json` should not be edited directly as these changes will be overwritten on an update.

```
cp config/default.json config/local.json
nano config/local.json
```

All options are stored within these configuration files. They are sorted by components and already set to sensible defaults.

### Environment variables

You can also use environment variables to configure room-assistant, which would be a good choice for Docker containers. The variables are named similar to the JSON structure of the filesystem configuration, e.g. `MQTT_USERNAME`. The names and required values are also listed below.

## Settings

### General

The general options can be found at the root of the configuration object. They configure the overall behavior of the application. 

| **Filesystem** | **Environment** | **Data type**                                         | **Default**    | **Explanation**                                                                         |
|----------------|-----------------|-------------------------------------------------------|----------------|-----------------------------------------------------------------------------------------|
| services       | SERVICES        | Filesystem: array Environment: comma-separated string | `[]`           | List of the components to be loaded, service IDs to enter here can be found below       |
| room           | ROOM            | string                                                | `default-room` | Room name of this instance, which will be used by Home Assistant to categorize the data |

**Example**

```json
{
  "services": ["mqtt", "ble", "shell"],
  "room": "example-room"
}
```

### Console

**Service ID:** console

The console service prints out any data that is found to the console. It is great for testing and debugging your setup.

### MQTT

**Service ID:** mqtt

The MQTT service publishes the data to an MQTT instance, where it can be found by other tools like Home Assistant. If you do not already have a server running you can simply use the [embedded broker in Home Assistant](https://www.home-assistant.io/docs/mqtt/broker#embedded-broker).

It is recommended, but not required, to create a new user for each room/instance.

| **Filesystem**     | **Environment**          | **Data type** | **Default**        | **Explanation**                                                                                                    |
|--------------------|--------------------------|---------------|--------------------|--------------------------------------------------------------------------------------------------------------------|
| url                | MQTT_URL                 | URL           | `mqtt://localhost` | URL of your MQTT server, starting with one of the following protocols: mqtt, mqtts, tcp, tls, ws, wss              |
| username           | MQTT_USERNAME            | string        |                    | Login username                                                                                                     |
| password           | MQTT_PASSWORD            | string        |                    | Login password                                                                                                     |
| rejectUnauthorized | MQTT_REJECT_UNAUTHORIZED | boolean       | `true`             | Whether certificates should be checked for secure connections - set to `false` when using self-signed certificates |

**Example**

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

### Bluetooth Low Energy / iBeacon

**Service ID:** ble

The Bluetooth Low Energy service scans for advertisement packages that other devices, like iBeacons or Bluetooth tags intended for keeping track of item positions. A list of definitely supported USB adapters is maintained [here](https://github.com/noble/noble/wiki/Compatible-Devices), but almost everything supported by your system should also work for room-assistant.

You can use any of the plenty different Bluetooth tag, smart armband or iBeacon products out there - as long as they send out a constant id. An example would be the [RadBeacon Dot](https://store.radiusnetworks.com/collections/all/products/radbeacon-dot) or the [iB001W](https://www.beaconzone.co.uk/iB001W?search=iB001W). A search on Google or your preferred hardware provider should yield plenty other results.

An estimated distance in meters is given back with each discovery, due to many influencing factors this is not an exact measurement however. iBeacons will generally see notably more accurate results. To avoid reporting too much noise this component smoothes distance data using a [Kalman filter](https://en.wikipedia.org/wiki/Kalman_filter).

To run room-assistant without root/sudo you need to give node Bluetooth scanning permissions on your system:

```bash
sudo setcap cap_net_raw+eip $(eval readlink -f `which node`)
```

| **Filesystem**  | **Environment**      | **Data type** | **Default**     | **Explanation**                                                                                                                                                       |
|-----------------|----------------------|---------------|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| channel         | BLE_CHANNEL          | string        | `room_presence` | Channel that beacon data of all rooms is collected in                                                                                                                 |
| useAddress      | BLE_USE_ADDRESS      | boolean       | `false`         | Publish Bluetooth MAC address instead of UUID if found, may be useful if the UUID is observed to be inconsistent                                                      |
| whitelist       | BLE_WHITELIST        | array         | `[]`            | Whitelist of Bluetooth IDs/MACs which may be published, an empty list disabled this mechanism and lets all data be published                                          |
| maxDistance     | BLE_MAX_DISTANCE     | float         | `0`             | Maximum estimated (not smoothed) distance in meters which may be published                                                                                            |
| updateFrequency | BLE_UPDATE_FREQUENCY | int           | `0`             | Seconds that the service should wait between publishing found events for each device, `0` disables the throttling                                                     |
| processIBeacon  | BLE_PROCESS_IBEACON  | boolean       | `true`          | Process additionally iBeacon data if available, affects ID and distance estimation                                                                                    |
| onlyIBeacon     | BLE_ONLY_IBEACON     | boolean       | `false`         | Only allow iBeacons to be published                                                                                                                                   |
| majorMask       | BLE_MAJOR_MASK       | hex           | `0xFFFF`        | Filter out bits of the major id to make dynamic values with encoded information consistent for filtering, see [#20](https://github.com/mKeRix/room-assistant/pull/20) |
| minorMask       | BLE_MINOR_MASK       | hex           | `0xFFFF`        | Filter out bits of the minor id to make dynamic values with encoded information consistent for filtering, see [#20](https://github.com/mKeRix/room-assistant/pull/20) |

**Example**

```json
{
  "ble": {
    "channel": "room_presence",
    "useAddress": false,
    "whitelist": ["bttagid1", "ibeaconid-major-minor"],
    "maxDistance": 10,
    "updateFrequency": 0,
    "processIBeacon": true,
    "onlyIBeacon": false,
    "majorMask": "0xFFFF",
    "minorMask": "0xFFFF"
  }
}
```

### GPIO

tbd

### Shell

tbd

### Prometheus

**Service ID:** prometheus

**Requires:** api

The [Prometheus](https://prometheus.io) lets you monitor room-assistant easily. Currently only generic Node process statistics are published, this is however intended to be extended at some point.

To configure your Prometheus installation to grab the data you can add the following to its configuration:

```yaml
scrape_configs:
  - job_name: 'RoomAssistant'
    static_configs:
      - targets:
        - '192.168.10.100:3000'
        - '192.168.10.101:3000'
```

### API Gateway

**Service ID:** api

The API gateway publishes some room-assistant data to the web via HTTP and is only a supporting component, which is e.g. needed by the Prometheus service.

| **Filesystem** | **Environment** | **Data type** | **Default** | **Explanation**                           |
|----------------|-----------------|---------------|-------------|-------------------------------------------|
| port           | API_PORT        | port          | `3000`      | Port that the HTTP server is listening on |

**Example**

```json
{
  "api": {
    "port": "3000"
  }
}
```
