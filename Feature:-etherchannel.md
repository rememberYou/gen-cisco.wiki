The `etherchannel` feature allows you to configure the EtherChannel settings for a switch.

## EtherChannel settings
~~~ ini
[etherchannel]
range=Fa0/1-Fa0/2

# Available modes:
#   access
#   dynamic
#   trunk
mode=trunk

# Available protocols:
#   lacp
#   pagp
protocol=pagp

channel-group=1
# Available modes:
#   active
#   auto
#   desirable
#   on
#   passive
#   pagp
channel-mode=auto
~~~