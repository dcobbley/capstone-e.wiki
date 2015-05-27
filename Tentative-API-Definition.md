It should go without saying that all of this can be changed as necessary.

# The FFOSBR Object

The library itself can be instantiated as a FFOSBR object.

## FFOSBR Properties

The FFOSBR class contains the following properties:
* A list of FManager objects. There is an FManager for each type of personal data we back up; conceptually, FManager can be considered an interface which can be implemented by new classes to add functionality. See below for details.

## FFOSBR Methods

### FFOSBR.options()

The <code>options()</code> method returns a dictionary representing the application's user configuration as a series of key/value pairs.

# FManagers

FManager acts as an interface. We can add new functionality (i.e. backup new types of user data) by creating new classes that implement this interface.

## FManager Properties

### FManager.name

The FManager's <code>name</code> is a string which identifies which type of user data it manages. This string can be used as a key to search the <code>FFOSBR.options()</code> dictionary to determine whether or not backup of this data type is enabled.

### FManager.incrementalBackupEnabled

The FManager's <code>incrementalBackupEnabled</code> property specifies whether or not it's possible to back up this type of user data incrementally. If not, we could either report an error or perform an initial backup; this remains to be decided.

## FManager Methods

FManagers should implement, at minimum, the following functions. For now, we'll say that all of them return a boolean indicating success or failure.

### FManager.initialBackup()

The <code>initialBackup()</code> method takes everything on the device and copies it to the backup medium in an appropriate manner.

### FManager.incrementalBackup()

The <code>incrementalBackup()</code> method copies anything that has changed on the device to the backup medium. This happens if and only if the FManager's <code>incrementalBackupEnabled</code> property is <code>true</code>.

### FManager.clear()

The FManager's <code>clear()</code> method erases the data present on the backup medium.

### FManager.destructiveRestore()

The FManager's <code>destructiveRestore()</code> method erases the data on the device and replaces it with a copy of the data from the backup medium.

### FManager.nondestructiveRestore()

The FManager's <code>nondestructiveRestore()</code> method copies any data from the backup medium that does not already exist on the device, but does not remove anything from the device.

## Implementing the FManager

I've heard rumors that it's possible to declare interfaces in JavaScript. If so, we'll do that. Otherwise, every class derived from FManager should have unit tests that verify that the requisite properties and methods exist.