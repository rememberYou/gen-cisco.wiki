The `eigrp` feature allows you to configure the EIGRP settings for a router.

## EIGRP settings
~~~ yaml
eigrp:
  # Autonomous system number
  # Available values:
  #   1-65535
  process: 1
  # Supress routing updates on an interface
  passive_interface: Gi0/0
  # Specifies a neighbor router
  networks:
    # <network> <wild card bits>
    - network: 192.168.0.0 0.0.0.255
    - network: 192.168.1.0 0.0.0.255
~~~