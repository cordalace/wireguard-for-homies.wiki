# Common

- `/cancel` - cancel the current operation

# Homies (users)

- `/newhomie` - create a new homie (telegram bot user)
- `/listhomies` - list homies (telegram bot users)
- `/deletehomie` - delete an existing homie (telegram bot user)

# Devices

- `/newdevice` - create a new device
  - asks for device name
  - asks for IP pool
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

# IP pools

- `/newpool` - create a new IP pool
  - asks for pool CIDR
  - congratulates and replies with CIDR
- `/listpools` - list IP pools
  - `Show devices` - show IP pool devices
  - `Delete IP pool` - delete current IP pool
  - `Back to IP pools list` - back to IP pools list
- `/deletepool` - delete an existing IP pool
  - shows custom keyboard with IP pool list
  - replies "You have deleted IP pool {{cidr}}"

# Server

- `/setendpoint` - set server endpoint (used to generate client configs only)
  - asks for IP address
  - congratulates and replies with endpoint
- `/setport` - set server listen port
  - asks for port
  - congratulates and replies with listen port
- `/stats` - show server info and device statistics
- `/restart` - restart the server
