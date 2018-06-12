IFTTT - IF THIS THEN THAT is a platform to create chains of conditional statement called "applets". 
Slock.it Cloud triggers your applet that invokes specified event, including IoT device control that supported on IFTTT, such as smart locks and smart plugs, or many types of notification service.
At the moment, Slock.it Cloud can control one device connected to IFTTT per wallet. This inconvenience is expected to be changed in the future. 

## Requirements
- IFTTT account.

## Service authorisation
IFTTT supports many providers and it usually require an account setting to allow IFTTT to control provider's object (e.g, IoT device, service). 
Once you decided which provider's device to be linked to a Slock on Slock.it, log in IFTTT and proceed to "Services" tab on "My Applets" page. Look up the provider and open the page, then click "Connect" to authorise with the provider.
In addition, Slock.it Cloud uses "Webhooks" service to trigger an Applet. Please open "Documentation" page on (Webhooks)[https://ifttt.com/maker_webhooks], and note down "your key" for later. 

## Creating an Applet
Firstly, go to "My Applets" and click "New Applet", then click "if +this" to create a trigger. Select "Webhooks" and fill in "Event Name"(for example, "open" if applet's action is opening door"), then click "Create trigger". Click "+that" to create actual action part. Choose desired service and complete process. 

## Slock.it Cloud Configuration
On Slock.it App, open "Sharing"=>"Access" and tap "Configure Cloud". Select "IFTTT" then fill in "key" that you got on "Documentation" page, and actions that you used as "Event Name" in trigger. This actions can be more than one by separating with "," - for example, "open,lock,unlock", in case you intend to create more applets. 