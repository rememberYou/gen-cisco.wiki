The `ospf` feature allows you to configure the basic settings for a router.

## OSPF settings
~~~ ini
[ospf]
process=1
router-id=1.1.1.1
cost=100
area=0
passive-interface=Fa0/1
network=192.168.0.0
wildcard=0.0.0.255
reset=true
~~~