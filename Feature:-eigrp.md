The `eigrp` feature allows you to configure the EIGRP settings for a router.

## EIGRP settings
~~~ yaml
eigrp:
  process: 1
  passive_interface: Gi0/0
  networks:
    - network: 192.168.0.0 0.0.0.255
    - network: 192.168.1.0 0.0.0.255
~~~