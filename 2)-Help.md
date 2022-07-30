## Automate for Android
[Automate for Android](https://llamalab.com/automate/), this nifty tools can turn any android into a powerfull automation device<br>
I [share a flow](https://llamalab.com/automate/community/flows/34512) that will allow to restart the keypad if the connection is lost with hAlarm, it can also send SMS in case of alarm !<br>
That will strengh the keypad reliabilty and avoid the need of a GSM shield<br>
Into the flow, you need to define your keypad ident, the logger IP and link cloud messages to your Google account<br>

Some android devices have some sort of energy saver app that kill apps.<br>
Sadly they disable Automate/Google services running in background and didn't allow to do his job if it dosen't run in foreground.<br>

Check that [website](https://dontkillmyapp.com/) for tricks. In my case i also have to allow "Start in background" and "Show on lock screen" Google Play services for instants apps.

## How-to start hAlarm in full screen on my keypad
To make a short cut allowing hA in full screen.<br>
Open the page in Chrome, click on triple dots, then "add to home screen"<br>
If you use automate, you need to save the link with device ident as url/keypad/index.php?kpident=A2lite

## Tampers
To use tampers, you need to push the info to the logger. It can be done using an ethernet shield and passing data to tamper's form.<br>
But i haven't find the way to push data via USB.