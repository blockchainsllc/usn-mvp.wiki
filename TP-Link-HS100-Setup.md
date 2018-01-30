# Introduction
The [TP-Link HS100 Smart Plug](http://www.tp-link.com/us/products/details/cat-5516_HS100.html) is fairly simple to use and install. It and can be used with the Slock.it app both via the [Slock.it Pi](slock.it-pi) or the [Slock.it cloud](slock.it-cloud).

## Kasa app
Follow the instructions in the device's user's manual to set it up. By the time that this article was written the Kasa app was required to configure the smart plug. If this is not the case anymore please add a comment or write an [issue](https://github.com/slockit/usn-mvp/issues) in this repository.

***

## Slock.it Pi
After setting up your smart plug, it must appear listed on the welcome screen of the [Kasa app](kasa-app).


### Enabling the local network access
1. Open the Kasa app on the mobile that has the smart plug set up.
2. Select the installed smart plug in the welcome screen.
3. On the device's information screen click on the cog in the top right corner.
![step 1](https://github.com/slockit/usn-mvp/blob/master/images/hs100-1.png)
4. Disable the "Remote Control" option.
![step 2](https://github.com/slockit/usn-mvp/blob/master/images/hs100-2.png)![step 3](https://github.com/slockit/usn-mvp/blob/master/images/hs100-3.png)
5. Check if the message "Local Wi-Fi control only" is showing on the previous screen.
![step 4](https://github.com/slockit/usn-mvp/blob/master/images/hs100-4.png)

### Configuring Home Assistant
1. Open the Slock.it app on the mobile that has the smart plug set up.
2. Select the installed smart plug in the welcome screen.
3. On the device's information screen click on the cog in the top right corner.
![step 1](https://github.com/slockit/usn-mvp/blob/master/images/hs100-1.png)
4. Disable the "Remote Control" option.
![step 2](https://github.com/slockit/usn-mvp/blob/master/images/hs100-2.png)![step 3](https://github.com/slockit/usn-mvp/blob/master/images/hs100-3.png)
5. Check if the message "Local Wi-Fi control only" is showing on the previous screen.
![step 4](https://github.com/slockit/usn-mvp/blob/master/images/hs100-4.png)

***

## Slock.it Cloud