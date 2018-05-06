The `nat` feature allows you to configure the NAT settings for a router.

## NAT settings
~~~ yaml
nat:
  address_trans:
    - output: inside
      ip: 172.16.20.1 255.255.255.128
    - output: output
      ip: 209.165.200.225 255.255.255.252
~~~