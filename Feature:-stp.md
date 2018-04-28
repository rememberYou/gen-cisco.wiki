The `stp` feature allows you to configure the Spanning Tree settings for a switch.

## STP settings
~~~ ini
[stp]
# Can be a range (e.g.: 3-5)
vlan=1
# Available values:
#   primary
#   secondary
root=primary

# Available modes:
#   pvst
#   rapid-pvst
mode=rapid-pvst

interface=Fa0/1
# Can be a range (e.g.: 3-5)
int-vlan=1
# Must be a multiple of 16 [0-240]
port-priority=128

int-range=Fa0/1-Fa0/3
portfast=true
bpduguard=true
~~~