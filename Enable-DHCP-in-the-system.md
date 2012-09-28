### One-time DHCP

Once you have the ethernet activated in the kernel, by using the cfa-10049-ethernet or later kernel branch, you can get an IP address by using the command
> udhcpc

This will retrieve an IP address, set the gateway, the route, etc. according to the DHCP reply.

### Activate the DHCP at each boot

To tell the system to do a DHCP request at each boot, you will need to modify a bit the configuration files in the system.

> vi /etc/network/interfaces

And add the following two lines at the end of the file
> auto eth0

> iface eth0 inet dhcp