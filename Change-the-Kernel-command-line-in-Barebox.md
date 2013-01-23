Barebox for the CFA-10036 now supports having a custom environment, stored in the second partition of the SD card.

That means that we will be able to modify the boot arguments directly from the barebox command line, and store them in a persistent way, without having to modify the barebox source code.

Buildroot also generates a custom environment image, that adds extra arguments to the kernel, for example to change the VID and PID reported by the USB OTG.

But one might need to test a particular kernel parameter. To do so, first stop the boot when barebox shows up.

Once you are in the barebox command line interface, to modify or add a new parameter, you need to edit the file `env/init/config-board`:
> edit env/init/config-board

Once you are in the editor, you can either add a new parameter, or modify an existing one.
To add a new one, you should add a line like this one
> global linux.bootargs.whatever="parameter=value"

Every barebox variables beginning with `linux.botargs.` will be concatenated by barebox to generate the kernel command line, so the real variable name has no impact at all, as long as it has the right prefix.

When you're done, you can save and quit the editor by doing CTRL+D.

Finally, to make your changes persistent and actually store these changes to the SD card, do `saveenv`. Otherwise, the new values will be used at the next kernel boot, but will be lost after that.

You can then boot the kernel with your changes by doing the command `boot`.