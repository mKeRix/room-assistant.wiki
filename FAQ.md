### room-assistant fails to install packages on startup!

For some services we require modules that need to be built from scratch. This for example the case for the `ble` component. First check the configuration details of the service and make sure all required packages are installed (if there are any).

If you still receive an error after that, e.g. `not found: make` or complaints about missing Python (version 2.7 is required) try running: `apt-get install python build-essential`.

### Package installation fails because I use a different version of Python than required!

The installer will look for the `python` binary, which you can't change without modifying the code. Luckily you can just install the dependencies you need manually and specify a Python 2.7 binary by running `npm install package@version --no-save --no-package-lock --python=/path/to/python2.7`. Please substitute the values accordingly, you can find the dependencies you need for the services you wish to start in `dependencies.json`.