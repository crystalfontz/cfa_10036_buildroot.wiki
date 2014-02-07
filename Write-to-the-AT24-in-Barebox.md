During production, we will need to write the board variant ID to the AT24 EEPROM found on every expansion board. This ID will then be used to identify if an expansion board has been plugged in and what expansion board it is.

To do so, first, when the board boots up, with an expansion board plugged in, stop the boot when barebox asks if you want to stop autoboot by hitting any key.

Then, execute the command 
> mw -b -d /dev/eeprom0 0x0+0x1 boardid

The detail of the board IDs can be found on the [flashing procedure page](Factory-Flashing-Procedure) or below:

  * The second ROM to flash if needed is the AT24 EEPROM found on the CFA-10037, CFA-10049, CFA-10057 (CFA-920), and CFA-10058 (CFA-921). For now, only the first byte of this EEPROM is used to store the variant ID of the expansion board it is found on. These values must be set according to the following table:

    * <table>
        <tr>
          <th>Board Name</th><th>Board ID</th>
        </tr>
        <tr>
          <td>CFA-10037</td><td>0x1</td>
        </tr>
        <tr>
          <td>CFA-10049</td><td>0x2</td>
        </tr>
        <tr>
          <td>CFA-10055</td><td>0x3</td>
        </tr>
        <tr>
          <td>CFA-10056</td><td>0x4</td>
        </tr>
        <tr>
          <td>CFA-10057</td><td>0x5</td>
        </tr>
        <tr>
          <td>CFA-10058</td><td>0x6</td>
        </tr>
      </table>