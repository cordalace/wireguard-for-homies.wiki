# Common

- `/cancel` - cancel the current operation

# Homies (users)

- `/newhomie` - create a new homie (telegram bot user)
- `/listhomies` - list homies (telegram bot users)
- `/deletehomie` - delete an existing homie (telegram bot user)

# Devices

- `/newdevice` - create a new device
  - asks for device name
  - asks for subnet
  - asks for PSK (on/off)
  - congratulates and replies with bot config
- `/listdevices` - list devices
  - `Config as ini file` - download device peer config as INI file
  - `Config as archive` - download device peer config as ZIP-archived INI file
  - `Config as QR code` - download device peer config as QR code image
  - `Delete device` - delete current device
  - `Back to device list` - back to device list
- `/deletedevice` - delete an existing device
  - shows custom keyboard with device list
  - replies "You have deleted device {{name}}"

# Subnets

- `/newsubnet` - create a new subnet
  - asks for subnet CIDR
  - congratulates and replies with CIDR
- `/listsubnets` - list subnets
  - `Show devices` - show subnet devices
  - `Delete subnet` - delete current subnet
  - `Back to subnet list` - back to subnet list
- `/deletesubnet` - delete an existing subnet
  - shows custom keyboard with subnet list
  - replies "You have deleted subnet {{cidr}}"

# Server

- `/sethostname` - set server endpoint hostname (used to generate client configs only)
  - asks for hostname (IP address or domain name)
  - congratulates and replies with endpoint
- `/setport` - set server listen port
  - asks for port
  - congratulates and replies with listen port
- `/stats` - show server info and device statistics
- `/restart` - restart the server
