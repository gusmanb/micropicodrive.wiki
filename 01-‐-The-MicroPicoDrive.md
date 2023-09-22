# The main unit

The main unit of the mpd is based on a Raspberry Pico, the Pico PIO units are the perfect tool for replicating the microdrive ULAs.

The unit is installed inside the QL where the drives would be placed and they expose an edge connector to plug the cartridges. 

<img src="https://github.com/gusmanb/micropicodrive/assets/4086913/f5f121e9-ecf2-44cb-9eff-174204f97127" width="50%" height="50%" />

# The cartridge

The cartridge contains the main user inteface and the storage. This cartridge can be hot-plugged, and once a microdrive image is loaded into the unit it can be safely removed as the image is loaded into the pico's memory. Also, if you want to save any change that has been done to a loaded cartridge you can re-insert it and store the image, the device will remount the same image file.

<img src="https://github.com/gusmanb/micropicodrive/assets/4086913/dffb2852-1720-4bee-b6cf-0d376c663f60" width="50%" height="50%" />