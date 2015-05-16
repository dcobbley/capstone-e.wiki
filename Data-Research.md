Information about the Device Storage API can be found here: https://developer.mozilla.org/en-US/docs/Web/API/Device_Storage_API

An example Contact Export app: https://github.com/soapdog/firefoxos-sample-app-contact-exporter

App permissions reference: https://developer.mozilla.org/en-US/Apps/Build/App_permissions

# Storage Areas

* sdcard is the name of both the sdcard and internal storage, for reasons I cannot explain.
* apps
* music
* pictures
* videos

We have to declare which of these areas we want access to in our application manifest; I'm assuming we'll take most, if not all, by the end of the project.

# Reading files

We can either grab files by name or by iterating over files in one of the above storage locations. We'll probably be interested in the latter. See the code snippets on the Device Storage API page listed above for examples of how to do this.

# Listening for Changes

It's possible to have events listen for changes made to storage areas. Since our backup will likely be periodic instead of constant, we probably won't need to do this, but it's worth knowing that the option exists.