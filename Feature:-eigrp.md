The `eigrp` feature allows you to configure the EIGRP settings for a router.

## EIGRP settings
~~~ yaml
eigrp:
  # Autonomous system number (must be the first line)
  # Available values:
  #   1-65535
  process: 1
  # Available values:
  #   False: Disable automatic network number summarization
  #   True: Enable automatic network number summarization
  auto_summary: False
  # Supress routing updates on an interface
  passive_interface: Gi0/0
  # Specifies a neighbor router
  networks:
    # <network> <wild card bits>
    - network: 192.168.0.0 0.0.0.255
    - network: 192.168.1.0 0.0.0.255
  # Sets load balancing variance
  # Available values:
  #   1-128
  variance: 2
~~~