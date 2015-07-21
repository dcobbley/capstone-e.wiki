# FFOSBR API

### Backup module
##### FFOSBR.backup(type, oncomplete)
Saves specified file type to external storage device. Callback is invoked upon completion. 
If an error occurred, it will be passed as the first parameter to the callback, "oncomplete".


### Clean module
##### FFOSBR.clean(type, oncomplete)
Deletes specified file types from external storage device. Callback is invoked upon completion. 
If an error occurred, it will be passed as the first parameter to the callback, "oncomplete".


### History module
##### FFOSBR.History.getDefault()
WIP

##### FFOSBR.History.loadHistory()
WIP

##### FFOSBR.History.get(field, subfield) 
WIP

##### FFOSBR.History.validateAll(potentialHistoryObject) 
WIP

##### FFOSBR.History.validateEntry(potentialHistoryEntry) 
WIP

##### FFOSBR.History.validateEntryField(field, value) 
WIP

##### FFOSBR.History.set(fieldNameOrHistoryObject, historyValue)
WIP

##### FFOSBR.History.get(field, subfield)
WIP


### Storage module

##### FFOSBR.Storage.fileExists(fname, oncomplete)
Reports whether or not a file exists in a given storage.

##### FFOSBR.Storage.populate()
Enumerates all files on storage and adds them to the "files" object. 
This is used for tracking what files exist in the storage at all times.

##### FFOSBR.Storage.sanitizeFilename(fname)
Sanitizes file names such that they are valid object keys.


### Restore module

##### FFOSBR.restore(onerror)
Writes files stored in a Ffosbr backup back to Firefox OS. The contents restored depends on the backup present. Valid data types are: apps, music, photos, videos, contacts, and settings. If an error occurs, restore tries to call the "onerror" handler.


### Utilities module

##### FFOSBR.Utilities.isFunction(functionToCheck)
Determines whether an object is a function.

##### FFOSBR.Utilities.contactToVcard(inContact)
WIP



