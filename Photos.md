Team B of sprint number 2.
Put all relevant information here. Links and other resources.
## Using the getDeviceStorage API makes getting photos from either the card or internal memory easy.
You just tell it you want a file by name, or enumerate through all and it works well.

## Downside

We think you have to change settings to internal or external SD card and then getDevice("sdcard") will return which ever you are switched to. The problems is getDevice("pictures") also gets from the same volume so you can't get from one to the other. Looks like gallery fakes the funk by using a local database. David found the code in the settings app on github that should switch between the two cards if we need it, but the dependencies are making it difficult to snag for testing. It could be a hardware issue with the flame using the same pins to access both card making only one of them available at a time.  

Worst case is that we must buffer a limited amount of photos that we read off of the main storage, pause while we switch the external storage, and then resume to push the photos to the SD card.

* Still need to find the exact functionality to switch storage mediums. 
[Gaia settings](https://github.com/mozilla-b2g/gaia/blob/master/apps/settings/js/media_storage.js)

***

## Alternatives
Please find a way around this. Preferably we would like to be able to open the location of the main storage, and simultaneously open up the External storage to be able to pipe it through easier.


***

# Overall Tasks
* Fetch Storage Mediums

* Fetch/put photos

         -Main memory

         -External memory

* Restore

         -Un-put

         -De-fetch

         -conflict resolution

* Directory - confirm with Team A

         -Create/navigate

         -How photo functionality will work with it

* Clean up restore

         -Delete backup


***
### Current Tasks that Have been assigned
Dave: 

- [ ]     De-fetch / Unput

Dean: 

-Testing

    - [ ] Conflicts

    - [ ] Directories

    - [ ] Learn QUnit

Kai:

    - [ ] Clean / delete backup

Thomas:

    - [ ] Fetch/Put photos