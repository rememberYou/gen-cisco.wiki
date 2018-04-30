The `etherchannel` feature allows you to configure the EtherChannel settings for a switch.

## EtherChannel settings
~~~ yaml
etherchannel:
  range: Fa0/1-Fa0/2
  mode: trunk
  protocol: pagp
  channel:
    - group: 1
      mode: auto
~~~