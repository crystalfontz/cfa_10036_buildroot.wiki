In order to work properly, the CFA-10036 and its expansion boards expects to have some values stored in their ROMs during production. This page aims at describing what's needed and what the software expects to be filled.

  * The first ROM is the OCOTP found on the iMX28 SoC (and thus on the CFA-10036). Since the OCOTP is a one-time write ROM, we are using it to store the NIC part of the MAC address. This value must be unique across all Crystalfontz devices.
    * [OCOTP flashing procedure](Write-to-the-OCOTP-in-Barebox)

  * The second ROM to flash if needed is the AT24 EEPROM found on the CFA-10037 and CFA-10049. For now, only the first byte of this EEPROM is used to store the variant ID of the expansion board it is found on. These values must be set according to the following table:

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
    * [AT24 flashing procedure](Write-to-the-AT24-in-Barebox)
