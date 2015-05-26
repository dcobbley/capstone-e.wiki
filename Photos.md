Team B of sprint number 2.
Put all relevant information here. Links and other resources.
## Using the getDeviceStorage API makes getting photos from either the card or internal memory easy.
You just tell it you want a file by name, or enumerate through all and it works well.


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


- [x] Conflict testing
      -- If a file already exist the .add method will fail with the error that the file cannot be modified.
- [x] Directories testing
      -- To add a file to a directory simply provide the full specify the full path as the name argument to the .add method
- [ ] Learn QUnit

Kai:

- [ ] Clean / delete backup

Thomas:

- [ ] Fetch/Put photos