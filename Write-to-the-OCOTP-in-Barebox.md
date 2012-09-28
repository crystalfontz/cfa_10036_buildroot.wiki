We want to be able to write to the OCOTP to store the device-specific part of the MAC address (NIC), so that it will be stored permanently on the board.

First, when the board boots up, stop the boot when barebox asks if you want to stop autoboot by hitting any key.

Then, execute the command
> ocotp0.permanent_write_enable=1

That says to the ocotp driver that you really want to write to it.

After that, we can really store some data to it, using the command
> mw -d /dev/ocotp 0 0x00010203

If you want the final MAC address to be 58:B9:E1:01:02:03

Then, it's done, you can restart the normal boot by using
> boot

