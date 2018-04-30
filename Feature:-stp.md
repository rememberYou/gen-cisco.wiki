The `stp` feature allows you to configure the Spanning Tree settings for a switch.

## STP settings
~~~ yaml
stp:
  priorities:
    - vlan: 1
      root: primary
    - vlan: 10
      root: secondary
  mode: rapid-pvst
  interface_priorities:
    - interface: Gi0/1
      vlan: 1
      priority: 128
  interfaces:
    - range: Fa0/1-Fa0/3
      portfast: True
      bpduguard: True
    - range: Fa0/4-Fa0/6
      portfast: True
      bpduguard: False
~~~