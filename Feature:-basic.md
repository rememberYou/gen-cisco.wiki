The `basic` feature allows you to configure the basic settings for a switch and/or router.

## Router
### Basic settings
~~~ ini
[basic]
hostname=R1
disable-dns=true
password-encryption=true
banner=The router is for authorized personnel only.
~~~

## Switch
### Basic settings
~~~ ini
[basic]
hostname=SW1
disable-dns=true
password-encryption=true
banner=The switch is for authorized personnel only.
gateway=192.168.1.1
~~~