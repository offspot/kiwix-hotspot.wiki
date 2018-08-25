The Raspberry Pi **does not include a hardware clock** which means that if the plug is not connected to Internet, the **date and time reported by the system are not reliable**.

If you need accurate time (MediaWiki/WikiFundi needs it for instance), **you will have to buy** a [separate Hardware Clock](https://afterthoughtsoftware.com/products/rasclock) and plug it to your Pi.

# RasClock

This Hwardware Clock (RasClock) is composed of a chip and a battery. The battery keeps the chip clocking at all time (when plugged).

The Clock is shipped either without a battery (`CR1220` `3V`) or with the battery aside (unplugged).

The RasClock needs to be configured the very first time it is used (or whenever after you remove its battery) to store a reference date into it. After that, as long as the battery is plugged and is not drained-out, the chip will tick and update the time.

# Configuring the clock (once)

![page_rasclock-install](/uploads/58643dc1b24890a6baf6ab9693bc58ef/page_rasclock-install.jpg)

1. Buy a RasClock module and a battery if not provided.
1. Insert the battery into the module, matching the `+` on both the module and the battery (the larger side of the battery facing you).
1. Plug the module into the RaspberryPi: connecting it on the corner of the long pins rows (GPIO connectors).
1. Insert a Kiwix plug image into the Pi and start it.
1. Connect to it via WiFi or Ethernet and access http://time.kiwix-plug.hotspot, replacing `kiwix-plug` with the name of your image.
1. Follow the instructions: if both time (System and Hardware) are OK, then you're good to go. If not, choose either Online or Offline mode depending on whether your Pi is connected to Internet or not.

![clock](/uploads/2c8075319cbc4094474ed3ed8b5dd989/clock.png)

**Note:** You can configure a clock on a Pi and install it on another Pi later. Configuration is just a matter of saving a reference time in the module.
