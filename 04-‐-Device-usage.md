# File management

So, you have your device(s) ready, now what? Well, first of all you need some images to load them. Even if you want to start with blank cartridges these need to exist on the SD card prior to its usage.

Format the SD card using FAT32 and place there your MDV images, you can create subfolders and navigate those from the cartridge. The device supports MDV images, IMG images and MPD images but the primary format and the one that will receive support is the MDV one. When I was developing the firmware I found that IMG files are not very well defined, I found at least three different formats and only one is supported, so if you can, avoid them. Finally the MPD images is a custom cartridge format, but... well, why another one if most of the emulators and devices use MDV? I might drop the support in the next versions and there is no utility to write those images :P

As mentioned, if you want a blank cartridge you must create it before using it in the drive, I have used the Petit Fat Filesystem library and it can read and write files, but not create new ones. You can create a file of 174930 bytes full of crap or totally empty and that's all you need, you can load it in the device and format it from your QL. If you want you can also use the MicroDriveTools to create empty images.

# User interface

Once the cartridge is connected, after two seconds it will greet you and it will show the first file/directory in the SD card. 

WARNING! DO NOT REMOVE THE CARTRIDGE OR THE SD CARD WHILE THERE IS ACTIVITY, ALWAYS WAIT TO REMOVE THE CARTRIDGE FOR THE UNIT TO BE IDLE. Once the unit is idle you can remove the cartridge and after it is removed the drive will continue working. Also, DO NOT INSERT THE CARTRIGE WHILE THE DRIVE IS BEING ACCESSED, ALWAYS WAIT FOR IT TO BE IDLE.

The device is used with three buttons and has three activity indicators.

<img src="https://github.com/gusmanb/micropicodrive/assets/4086913/efd83380-3cd9-46e0-b033-c3a3bbccc931" width="25%" height="25%" />

Navigate the SD card with the three buttons, "back" button will up a level in the folder hierarchy, "select" button will enter a folder or open an image and "next" button will show the next file/folder in the current folder.

Once you have selected an image the device will load it and when it's ready it will notify about it on the screen. At this moment you can remove the cartridge (or leave it there, is up to you :D).

To "eject" the cartridge push the back button, it will return to the sd card explorer. If you want to persist any change done to a cartridge image (you have created or modified files) press the "next/save" button while the cartridge is loaded, it will persist the changes in the sd card.

If you have removed the cartridge and want to persist any change connect it again to the same drive, it will automatically re-open the file that is loaded into the device and thus you will be able to save the changes.

