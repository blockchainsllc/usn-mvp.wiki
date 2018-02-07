Setting up the Slock.it Pi can be done in two major steps: the raspberry pi configuration and app discovery. Configuration can be resumed in burning a custom firmware into a sd-card, inserting it into the raspberry pi and powering it up. The discovery involves finding the pi on your local wifi network, claiming your ownership of it and finally adding a new slock. In-app experience should make the last very easy and comfortable.

## Requirements

In order to use the Slock.it Pi as Access-control for multiple devices, you need to meet these requirements:

- a raspberry pi Model B+ (including a 5V Power supply)
- SD-Card min. 8GB
- available Wifi-Network with Internet Access
- Hardware you want to control, which is supported by HomeAssistant (Please check here if your device is supported : 

The set-up process is hown by paul in this short video:

[![set up raspberry](https://img.youtube.com/vi/RyxMVld4pC4/0.jpg)](https://www.youtube.com/watch?v=RyxMVld4pC4)

## Step 1: Preparing the Firmware

First, Download our prepared Firmware from [HERE](https://mvp.slock.it/download/usn-image-raspian.zip)

This Image is about 1.3GB and will be updated on a regular basis. To uncompress the archive, a unzip tool is required. 

### Step 2: Writing the image to the SD card

You will need to use an image writing tool to install the image you have downloaded on your SD card.

Etcher is a graphical SD card writing tool that works on Mac OS, Linux and Windows, and is the easiest option for most users. Etcher also supports writing images directly from the zip file, without any unzipping required. To write your image with Etcher:

- Download [Etcher](https://etcher.io/) and install it.
- Connect an SD card reader with the SD card inside.
- Open Etcher and select from your hard drive the Raspberry Pi `.img` or  `.zip` file you wish to write to the SD card.
- Select the SD card you wish to write your image to.
- Review your selections and click 'Flash!' to begin writing data to the SD card.
 
For more advanced control of this process, see our system-specific guides:

- [Linux](https://github.com/raspberrypi/documentation/blob/master/installation/installing-images/linux.md)
- [Mac OS](https://github.com/raspberrypi/documentation/blob/master/installation/installing-images/mac.md)
- [Windows](https://github.com/raspberrypi/documentation/blob/master/installation/installing-images/windows.md)

## Step 3 : Configuring the WIFI

With the firmware on the SD card you can now put in the sd card and start the raspberry. Since there is no wifi-configuration yet, the raspberry will open up a hotspot called `USNPeer`.

Now it's time to use your smartphone in order to run through the set up wizard.

- Go to `Sharing > Access > + `. by clicking on the `+`- Icon you will be asked to choose the kind of Access-Control.  Select the `The Peer` !
- in case you have created multiple accounts, you will now be asked to select one, which will be the owner of the device and can be used to change configuration later.

