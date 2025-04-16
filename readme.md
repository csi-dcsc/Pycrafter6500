# Pycrafter 6500

## Overview
Pycrafter 6500 is a native Python controller for Texas Instruments' *dlplcr6500evm* evaluation module for DLP displays.

## Dependencies
The script is compatible with Python 2.x, and should work up to version 3.8 thanks to the kind controbution of Guangyuan Zhao (https://github.com/zhaoguangyuan123). 

The script requires *Pyusb* and *Numpy* to be present in your Python environment. The test script included requires the Python Image Library (*PIL* or *pillow*) for opening a test image. The device must have *libusb* drivers installed, for Windows users we suggest to install them= through Zadig (http://zadig.akeo.ie/), and selecting the *libusb_win32* driver.

## Setup
This project requires a managed USB connection. Depending on your system however, there may be conflicts between running a Python virtual environment and USB permissions.

On Linux, you may need to set a 'udev' rule to allow the user USB access. For this we need to know the vendor and product IDs. You can run

`lsusb`

and inspect the result. If you are connected to the Lightcrafter device then you should see something like

`Bus 003 Device 006: ID 0451:c900 Texas Instruments, Inc. DLPC900`.

Here, the vendor and product ID, repsectively, are 0451 and c900. With these, create a rule file at /etc/udev/rules.d/99-usb.rules with

`SUBSYSTEM=="usb", ATTR{idVendor}=="0451", ATTR{idProduct}=="c900", MODE="0666"`,
replacing your particular ID numbers as appropriate. You will then need to reload the rules,

`sudo udevadm control --reload-rules
sudo udevadm trigger`,

before unplugging and replugging the DMD (USB connection). 

If you want to use *poetry* to manage the Python runtime, then you can simply navigate to the root of the repository and run

`
poetry install
poetry run python test_code.py`.

If the second line runs without complaint, then the setup is working.


## Cite us
If you use this library for scientific publications, please consider mentioning the library and citing our work (https://doi.org/10.1364/OE.25.000949).

Special thanks to Ashu (@e841018) for contributing a fast encoder to the library, providing a great speedup to the process of loading images to the device.

## Features
- basic control of the evaluation module (modes selection, idle toggle, start/pause/stop sequences)
- upload of a sequence of EXCLUSIVELY BINARY images for "patterns on the fly" mode, with independent control of exposure times, dark times, triggers and repetitions number.


## Command list

- Open a connection to the DMD:
`import pycrafter6500
controller=pycrafter6500.dmd()
`
- set the DMD to idle mode
`controller.idle_on()`

- wake the DMD from idle mode 
`controller.idle_off()`

- set the DMD to standby
`controller.standby()`

- wake the DMD from standby
`controller.wakeup()`

- reset the DMD
`controller.reset()`

- change the dmd operating mode:
`controller.changemode(mode)`
#mode=0 for normal video mode
#mode=1 for pre stored pattern mode
#mode=2 for video pattern mode
#mode=3 for pattern on the fly mode



- define a sequence for pattern on the fly mode. 
`controller.defsequence(images,exposures,trigger in,dark time,trigger out, repetitions)`

Inputs are:

*images*: python list of numpy arrays, with size (1080,1920), dtype uint8, and filled with binary values (1 and 0 only)
*exposures*: python list or numpy array with the exposure times in microseconds of each image. Length must be equal to the images list.
*trigger in*: python list or numpy array of boolean values determing wheter to wait for an external trigger before exposure. Length must be equal to the images list.
*dark time*: python list or numpy array with the dark times in microseconds after each image. Length must be equal to the images list.
*trigger out*: python list or numpy array of boolean values determing wheter to emit an external trigger after exposure. Length must be equal to the images list.
*repetitions*: number of repetitions of the sequence. set to 0 for infinite loop.

Sequences can then be controlled as you would expect.
```python
controller.startsequence()
controller.pausesequence()
controller.stopsequence()
```

## Troubleshooting
If you get
`usb.core.USBError: [Errno 16] Resource busy`,
then the USB device is already claimed by the kernel, likely by a default system driver, so pyusb can’t talk to it directly.

You will need to detach the kernel driver (through pyusb) before trying to set configuration or claim interfaces.

```python
if self.dev.is_kernel_driver_active(0):
    try:
        self.dev.detach_kernel_driver(0)
        print("Detached kernel driver")
    except usb.core.USBError as e:
        print("Could not detach kernel driver: %s" % str(e))
```

This code should already exist in the latest build, but you can try running it manually.
