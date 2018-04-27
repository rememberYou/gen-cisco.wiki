The `rip` feature allows you to configure the RIP settings for a router.

## RIP settings
~~~ ini
[rip]
routing=true
network=192.168.0.0
version=1
auto-summary=false
redistribute=static
passive-interface=Gi0/0
update=30
invalid=180
hold-down=270
flush=240
~~~