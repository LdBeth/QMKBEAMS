# Beamspring 104 Round 1


A 104-key ANSI beamspring keyboard (Model F Labs Beamspring 104 Round 1) with a capacitive-sense matrix and xwhatsit controller.

* Keyboard Maintainer: [LdBeth](https://github.com/ldbeth)
* Hardware Supported: Model F Labs Beamspring Round 1 xwhatsit
* Hardware Availability: https://www.modelfkeyboards.com/store/

Build and flash (after setting up your build environment):

    qmk compile -kb beamspringr1 -km ldb
    qmk flash -kb beamspringr1 -km ldb

See the [build environment setup](https://docs.qmk.fm/#/getting_started_build_tools) and the [make instructions](https://docs.qmk.fm/#/getting_started_make_guide) for more information. Brand new to QMK? Start with our [Complete Newbs Guide](https://docs.qmk.fm/#/newbs).


## Bootloader

Enter the bootloader in 2 ways:

* **Physical reset button**: Short the PROG pins on the PCB
* **Keycode in layout**: FN+SPC+R
