The [TP-Link HS100 Smart Plug](http://www.tp-link.com/us/products/details/cat-5516_HS100.html) is fairly simple to use and install. It and can be used with the Slock.it app both via the [Slock.it Pi](slock.it-pi) or the [Slock.it cloud](slock.it-cloud).
Other supported but not tested models are:
- HS100
- HS105
- HS110
- HS200

## Kasa app
The Kasa app is, by the time that this article was written, required to configure the smart plug. Follow the instructions in the device's user's manual to set it up. If this is not the case anymore please add a comment or write an [issue](https://github.com/slockit/usn-mvp/issues) in this repository.

***

## Slock.it Pi
This step requires that the Slock.it Pi is [running and set up](https://github.com/slockit/usn-mvp/wiki/Set-up-the-Slock.it-Pi). It also requires that the TP-Link HS100 Smart Plug is connected and set up following the user's manual.
After setting up your smart plug, it must appear listed on the welcome screen of the [Kasa app](kasa-app).
For more components check [home-assistant components](https://home-assistant.io/components) list.

### 1. Enable the local network access in the HS100
1. Open the **Kasa app** on the mobile that has the smart plug set up.
2. Select the installed **smart plug** in the welcome screen.
3. On the device's information screen **click on the cog** in the top right corner.
4. Disable the **Remote Control** option.
5. Check if the message **Local Wi-Fi control only** is showing on the previous screen.
[<img src="https://github.com/slockit/usn-mvp/blob/master/images/hs100-1.png" width="150">](https://github.com/slockit/usn-mvp/blob/master/images/hs100-1.png)
[<img src="https://github.com/slockit/usn-mvp/blob/master/images/hs100-3.png" width="150">](https://github.com/slockit/usn-mvp/blob/master/images/hs100-3.png)
[<img src="https://github.com/slockit/usn-mvp/blob/master/images/hs100-2.png" width="150">](https://github.com/slockit/usn-mvp/blob/master/images/hs100-2.png)
[<img src="https://github.com/slockit/usn-mvp/blob/master/images/hs100-4.png" width="150">](https://github.com/slockit/usn-mvp/blob/master/images/hs100-4.png)

### 2. Share an asset using the HS100
1. Go to the menu button in top left corner of the Slock.it app.
2. Select "Sharing" option in the app menu.
3. Select Slock.it Pi in the list.
4. Add a new device and select TP-Link Switch from the list.

***

## Slock.it Cloud

### 1. Set up TP-Link Smart Plug on Kasa app
Please proceed ["How to connect my TP-Link Smart Plug/Switch to my home network via Kasa"](http://www.tp-link.com/us/faq-946.html) to set up the Smart Plug.

### 2. Create TP-Link Cloud Account
In order to control TP-Link Smart Plug, TP-Link Cloud Account is required. Please create an account as per [instructions](http://www.tp-link.com/us/faq-948.html).