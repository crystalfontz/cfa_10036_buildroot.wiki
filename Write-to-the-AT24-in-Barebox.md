During production, we will need to write the board variant ID to the AT24 EEPROM found on every expansion board. This ID will then be used to identify if an expansion board has been plugged in and what expansion board it is.

To do so, first, when the board boots up, with an expansion board plugged in, stop the boot when barebox asks if you want to stop autoboot by hitting any key.

Then, execute the command 
> mw -b -d /dev/eeprom0 0x0+0x1 <board_id>

The detail of the board IDs can be found on the [flashing procedure page](Factory-Flashing-Procedure)
