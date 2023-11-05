# Assembly of the main unit

There are some considerations when the main unit is going to be assembled.

First of all, the dessign shows a 7805 regulator, it can be used, but I would encourage to use a DC/DC buck converter. It must be a converter that can be placed horizontally, the vertical space is very limited and things like the Traco modules are too tall. Chinese modules that use three pins can be modified to fit simply by replacing the ones that come pre-soldered.

![imagen](https://github.com/gusmanb/micropicodrive/assets/4086913/22a8466f-4fbb-4cab-8dc2-2642b97fd680)

WARNING! Left unit Pico must be assembled on the botton-side using pin strips to avoid the Pico to collide with the metal casing of the keyboard!

Next, the unit is connected to the QL using a flat IDC cable, I wanted to use a male housing with a female connector in the unit but it is also too tall, so when you assemble it you must place two male connectors (the cable is a straight one, 7cm approx., no complications there) and solder one of them directly on the PCB. The other connector goes directly where the microdrives were connected, the IDC connector pins are thin enough to connect in the turned pins.

![imagen](https://github.com/gusmanb/micropicodrive/assets/4086913/fb9889d6-db52-423b-8778-5ba7c3db5856)

Finally, the edge connector needs to be filed a bit, the QL has two rails at the top case and those collide with the edge connectors, I have used a round file, just be ware to not to file too much as it can break the connector.

![imagen](https://github.com/gusmanb/micropicodrive/assets/4086913/eebba7ac-0bb5-4e39-8799-3997606af2b6)

# Assembly of the cartridge

The assembly of the cartridge is very easy, the only consideration to have is how to place the SD card module. I have used a module instead of an SD card slot directly to make it easier to assemble it. The other SMD components are very basic and you can retry the solderings in case of joints or bad solders, the SD car slots as they are plastic are very easily melted, so I think that using these modules will make it more accessible to anyone who wants to assemble it and is not an expert soldering SMD components.

The module is placed in the back side of the cartridge.

<img src="https://github.com/gusmanb/micropicodrive/assets/4086913/f4344335-9f5c-4a86-a714-f828cadeee11" width="25%" height="25%" />

The easiest way to assemble it is to put a bit of double-sided tape in the module, without sticking it to the cartridge pass one or two rigid wires through the module and the cartridge PCB holes and then stick the module to the cartridge using the wires as a guide, then proceed to put a wire on each pad and solder it on the module and the cartridge. I use for this kind of work resistor legs that I have around.

A final note, the cartridge will touch the edge of the QL, and as there are solder joints it can scratch the plastic, place a bit of duct tape or similar in the back side of the cartridge to prevent this.
