The `basic` feature allows you to configure the basic settings for a switch and/or router.

## Router
### Basic settings
~~~ yml
basic:
  # Configure the name of the router
  name: R1
  # Disable DNS Lookup
  disable_dns: True
  # Encrypts system passwords
  password_encryption: True
  # Sets MOTD banner
  banner: The router is for authorized personnel only.
  # Configures interfaces
  interfaces:
    - interface: G0/0
      ip: 172.16.20.1 255.255.255.128
      description: Link to the Fa0/1 interface.
      activate: True
      duplex: auto
      speed: auto
      nat: inside
  # Configures static routes
  routes:
    - route: 172.16.18.0 255.255.255.0 10.1.0.10
    - route: 172.16.19.0 255.255.255.0 10.1.0.20
    # Default
    - route: 0.0.0.0 0.0.0.0 10.1.0.30
  # Sets global CDP configuration subcommands
  cdp: True
  # Configure time-of-day clock
  timezone:
    name: CST
    utc: -6
  secure:
    # Stores a secure copy of the primary bootset in persistent storage
    boot_config: True
    # Enables Cisco IOS image resilience
    boot_image: True
~~~

---

## Switch
### Basic settings
~~~ yml
basic:
 # Configure the name of the router
  name: SW1
  # Disable DNS Lookup
  disable_dns: True
  # Encrypts system passwords
  password_encryption: True
  # Sets MOTD banner
  banner: The switch is for authorized personnel only.
  # Sets the address to default gateway
  gateway: 192.168.1.1
  # Configures interfaces
  interfaces:
    - interface: F0/1
      description: Link to Fa0/1 interface.
      # duplex: auto
      # speed: auto
      activate: True
  # Configures VLANs
  vlans:
    10: Users
    20: Voice
    30: Management
  # Sets MultiLayer Switching
  mls: True
  # Sets global CDP configuration subcommands
  cdp: True
  # Configure time-of-day clock
  timezone:
    name: CST
    utc: -6
  # Switching Database Manager
  sdm:
    # Available value:
    #  default
    #  qos
    bias: default
~~~