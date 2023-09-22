# Building the firmware

If you want to build yourself the firmware you need an installation of the Raspberry Pico SDK, it can be built under Windows, Linux or MacOS, that is up to you.
It should be straightforward using vscode, just open the folder, select the CMakeList.txt and do a "clean rebuild all projects", it will generate the UF2 file ready to be programmed into the pico.

# Programming the pico

The pico is the easiest microcontroller board out there, just connect the pico to a PC while pressing the "boot" button, it will be recognized as a drive and drop in it the UF2 image, that's it, the device is now ready to be used.

# Modifying the firmware

The firmware is fully commented so it should be easy for anyone to modify it. The only particularity that might be a bit difficult to understand is the core usage. I have used the two cores of the Pico, a core is used for the UI side (button interactions, I2C screen, SD card management, image management, etc) and the other is responsible of the device side that replicates the functionality of a microdrive. To intercomunicate the cores I have created an asynchronous event system, so when the device wants to notify somethig to the device or vice-versa it sends an event to a queue and the other side processes this queue when it is free to do it. It is a very simple technique used in many other systems but for someone that is not used to multi-threading programming it may be a bit confuse at a first.