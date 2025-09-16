# 📱 MeshCore Client UI and features

Let us assume you sucessfully flashed a bluetooth-capable LoRa device and downloaded the Companion client from the App Store, in this case, the Android version. 

- Android: https://play.google.com/store/apps/details?id=com.liamcottle.meshcore.android

Great! What can you do with it? The Client is designed to give you resilient, long range access to the MeshCore net so you can get in contact with other users. 

<img width="108" height="246" alt="Meshcore_splashscreen" src="https://github.com/user-attachments/assets/53a8da28-3881-4eef-82bc-0f42e5725c49" />

Tap the "connect" - button to find your device. Bluetooth needs to be enabled on your phone. 

<img width="108" height="246" alt="Meshcore_splashscreen_2" src="https://github.com/user-attachments/assets/cab51d62-e2c4-4adb-99dd-c9f84bbeebf4" />

After entering the PIN the phone should connect to the device.  

<img width="108" height="246" alt="Meshcore_splashscreen_3" src="https://github.com/user-attachments/assets/2aa408d8-a60a-4a10-858a-5843048af70a" />

###Advert button

Our test device already shows 2 contacts, but we want to find more. The easiest way is via a zero hop advert, so others can see your device. 

<img width="108" height="246" alt="Meshcore_splashscreen_4" src="https://github.com/user-attachments/assets/7aefb5a1-c25b-43ad-aa55-a7ca2031fc6e" />

Now every device that has heard your advert locally will popup a "New Contact found" message

_IMAGE MISSING BECAUSE MY NEXT RAK IS IN THE MAIL_

Users seeing this can choose to add you and make their own presence known, ignore you or just be busy with something else so it might not directly yield any results.

The option "Advert-Flood routed" will send an advert out, and every repeater (which you don't know exist yet) will forward that message. Many more people could be reached that way. _I don't know if that is actually how it works or if you need known repeaters in your contact list_

The option "Advert - to clipboard" will copy a rather complicated looking link to your clipboard so you can send it to a friend who isn't within reach. They can then import your contact details and try to establish a connection.

###Settings menu

<img width="216" height="492" alt="signal-2025-09-16-152813" src="https://github.com/user-attachments/assets/a531dd4b-0562-46dd-92cb-23bc11894617" />
The cogwheel button brings you in the settings menu of the companion radio / UI. 

This submenu starts with another way to make contact - a QR code that another user can scan and add you as a contact.

_UI DESIGNER MIGHT MOVE THAT INTO THE ADVERT MENU?_

Your details are shown, you can set your position by tapping the map icon to the right of the latitude/longitude info.




