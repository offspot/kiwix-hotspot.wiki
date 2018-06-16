# Requirements

Look at [requirements](System-Requirements) for per-platform details.

# Should I be *admin*/*root* to run it?

* On *Windows*, you need to be *admin* to run it.
* On *macOS* and *Linux*, you don't need privileges to run it, __unless__ you want to write directly to an SD-card (instead of just creating an image file). You will be prompted right after the beginning of the process (to `chmod` the device).

# Sizes

Two types of sizes are in use:

* __SD-card or Image file sizes__. Those are defined in `GB` (decimal) to match those of marketed SD-card's. If you want to build for a `64G` SD-card, enter `64` in the File image size input.
* __Contents sizes__ (projects, static contents) and __Free space__. Those are defined in `GiB` (binary) which is the most common format for file sizes.