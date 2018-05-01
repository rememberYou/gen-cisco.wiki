The `basic` feature allows you to configure the basic settings for a switch and/or router.

## Router
### Basic settings
~~~ yml
basic:
  name: R1
  disable_dns: True
  password_encryption: True
  banner: The router is for authorized personnel only.
  interfaces:
    - interface: G0/0
      ip: 172.16.20.1 255.255.255.128
      description: Link to the Fa0/1 interface.
      activate: True
    - interface: S0/0/0
      ip: 209.165.200.225 255.255.255.252
      description: Link to the Fa0/2 interface.
      activate: True
  routes:
    - route: 172.16.18.0 255.255.255.0 10.1.0.10
    - route: 172.16.19.0 255.255.255.0 10.1.0.20
    - route: 0.0.0.0 0.0.0.0 10.1.0.30
~~~

## Switch
### Basic settings
~~~ yml
basic:
  name: SW1
  disable_dns: True
  password_encryption: True
  banner: The switch is for authorized personnel only.
  gateway: 192.168.1.1
  vlans:
    10: Users
    20: Voice
    30: Management
~~~