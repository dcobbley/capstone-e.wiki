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

## FManager Methods

FManagers should implement, at minimum, the following functions:

### FManager.initialBackup()

### FManager.incrementalBackup()

### FManager.clear()

### FManager.destructiveRestore()

### FManager.nondestructiveRestore()

## Implementing the FManager

I've heard rumors that it's possible to declare interfaces in JavaScript. If so, we'll do that. Otherwise, every class derived from FManager should have unit tests that verify that the requisite properties and methods exist.