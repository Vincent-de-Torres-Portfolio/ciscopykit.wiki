# `ciscopykit`

Welcome to the `ciscopykit` wiki!

## Overview

`ciscopykit` is a network management toolkit for Cisco devices. It provides a set of classes and methods to manage network devices, interfaces, and configurations. With `ciscopykit`, you can easily perform various operations on Cisco devices, such as modifying attributes, adding/removing interfaces, assigning IP addresses, and more.

## Installation

You can install `ciscopykit` using pip:

```bash
pip install ciscopykit
```

## Usage

To use `ciscopykit`, you can import the necessary classes and start managing your network devices.

### Device Module

The `device` module provides classes to represent network devices and their interfaces. Here's an example of how to use the `Device` class:

```python
from ciscopykit.device import Device

# Create a new device
device = Device(device_type="Router", hostname="router1", site="site1")

# Modify the hostname and site of the device
device.modify_hostname("router2")
device.modify_site("site2")

# Add an interface to the device
device.add_interface("GigabitEthernet0/1")

# Remove an interface from the device
device.remove_interface("GigabitEthernet0/1")

# Get the list of active interfaces
interfaces = device.get_active_interfaces()

# Print the device details
print(device)
```

### Interface Module

The `interface` module provides a class to represent network interfaces. Here's an example of how to use the `Interface` class:

```python
from ciscopykit.interface import Interface

# Create a new interface
interface = Interface(name="GigabitEthernet0/1")

# Assign an IP address to the interface
interface.assign_ip_address("192.168.1.1")

# Remove the IP address from the interface
interface.remove_ip_address()

# Print the interface details
print(interface)
```

## Documentation

For detailed documentation of the `ciscopykit` modules and their classes, please refer to the following pages:

- [Device Module](/device-module)
- [Interface Module](/interface-module)

Feel free to explore the documentation and leverage the capabilities of `ciscopykit` for managing your Cisco network devices.

## Contributing

If you would like to contribute to `ciscopykit`, please follow the guidelines mentioned in the [CONTRIBUTING.md](https://github.com/devinci-it/ciscopykit/blob/main/CONTRIBUTING.md) file.

## License

`ciscopykit` is licensed under the MIT License. See the [LICENSE](https://github.com/devinci-it/ciscopykit/blob/main/LICENSE) file for more details.