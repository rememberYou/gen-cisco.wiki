The `rip` feature allows you to configure the RIP settings for a router.

## RIP settings
~~~ yaml
rip:
  networks:
    - network: 192.168.0.0
    - network: 192.168.1.0
  version: 1
  auto_summary: False
  redistribute: static
  passive_interface: Gi0/0
  timers:
    updates: 30
    invalid: 180
    hold_down: 270
    flush: 240
~~~