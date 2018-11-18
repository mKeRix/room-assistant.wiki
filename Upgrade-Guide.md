This wiki page serves as an upgrade guide between major room-assistant versions.

## 1.0.x to 1.1.x

Run `npm install` to get the latest versions of the dependencies.

**If you used the gpio or shell service:**

In room-assistant 1.1.x we integrated the MQTT auto discovery feature and enabled it by default. Either restructure the configuration of your room-assistant AND Home Assistant instances to support this features, or add `"autoDiscovery": false` to the root of your configuration object. For Docker this means adding `AUTO_DISCOVERY: false` to your environment variables.

**If you used the prometheus service:**

The api service is not needed anymore and was removed. You should remove it from your configured list of services as well. Furthermore you need to rename the `api` setting in JSON to `prometheus`. If you use Docker you need to rename the `API_PORT` environment variable to `PROMETHEUS_PORT`. Note that the default port changed to `3030`, as documented [here](https://github.com/mKeRix/room-assistant/wiki/Configuration#prometheus).

## 0.x.x to 1.0.x

Version 1.0 of room-assistant was rewritten from scratch to achieve a cleaner and more stable codebase. This means that there are a few breaking changes you should take care of when upgrading. Please work through the sections applicable to your setup.

### General

After downloading the newest codebase with `git pull` remove the `node_modules` directory completely to get a clean start. Also make sure that your current setup is ideally NodeJS 8 or higher and npm 5.7.1 or higher and run upgrades for those if needed. Then you can run `npm install --production` to get the new base dependencies. The service specific components will be installed on startup now.

You will have to redo your [configuration](https://github.com/mKeRix/room-assistant/wiki/Configuration) as the schema changed slightly. For Docker installations you may also use the new options for configuring via environment variables now.

Start by backing up your current configuration and making a copy of `config/default.json` as your new `config/local.json` (or use the environment variable syntax). You will need to change two main variables:

- `services` should be an array of service IDs that had `enabled: true` in your previous configuration
- `room` is equivalent to the old `mqtt.topic`

Support for the `unsafe` mode and `logging` to the filesystem has been removed.

### MQTT

The MQTT component remains unchanged, except for the removal of `topic` in favor of the above described setting `room`.

### Console

Console output does not have its own configuration settings anymore and just needs to be enabled in `services`.

### Bluetooth Low Energy and iBeacons

The BLE and iBeacon components have been merged into one. The configuration options have been changed accordingly:

- `use_mac` is now called `useAddress`
- `max_distance` is now called `maxDistance`
- `update_frequency` is now called `updateFrequency` and measured in seconds instead of milliseconds
- `blacklist` has been removed in favor of just a `whitelist`
- `processIBeacon` now determines whether iBeacon advertisement data should be processed or ignored, set to `false` if previously only using the BLE component
- `onlyIBeacon` now determines whether only iBeacons should be published, set to `true` if previously only using the iBeacon component
- `system_noise` has been removed
- `measurement_noise` has been removed

### Temper USB Sensors

Support for Temper sensors has been removed. If this is an issue for you, please open a new issue on Github.

### GPIO

The GPIO component has been changed to watch for changes instead of polling for them. The options are also now provided in array form and can all be changed for each device. What you previously had configured under `gpio.ports` should now be the content for `gpio` directly. Specifically this means:

- `port` is now called `pin` and references to the [BCM number](https://pinout.xyz) instead
- `retain` can now be set for each pin
- `interval` has been removed, as the component now watches for changes instead of polling
- `only_send_updates` has been removed and is now default behavior
- `qos` has been removed

### Shell

The shell component is largely the same, but has also been adapted to make all options available per command. You should move the contents of `shell.commands` directly to `shell`. More specifically the options were changed as follows:

- `interval` has been removed in favor of `cron`, a [cron pattern](https://crontab.guru) with accuracy up to seconds determining the execution pattern - if your `interval` was previously `60000` your cron setting should now be `0 * * * * *`
- `float` is now called `number`
- `retain` can now be set for each command separately
- `qos` has been removed
