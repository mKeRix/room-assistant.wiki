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

| **Filesystem** | **Environment** | **Data type**                                         | **Default**    | **Explanation**                                                                                              |
|----------------|-----------------|-------------------------------------------------------|----------------|--------------------------------------------------------------------------------------------------------------|
| services       | SERVICES        | Filesystem: array Environment: comma-separated string | `[]`           | A list of the components you want to load. You can find the component names down below.                      |
| room           | ROOM            | string                                                | `default-room` | The room name for your room-assistant instance, which will be used by Home Assistant to categorize the data. |

## TBD