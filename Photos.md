Team B of sprint number 2.
Put all relevant information here. Links and other resources.
## Small snag

You have to change settings to internal or external SD card and then getDevice("sdcard") will return which ever you are switched to. The problems is getDevice("pictures") also gets from the same volume so you can't get from one to the other. Looks like gallery fakes the funk by using a local database. David found the code in the settings app on github that should switch between the two cards if we need it, but the dependencies are making it difficult to snag for testing. It could be a hardware issue with the flame using the same pins to access both card making only one of them available at a time.  