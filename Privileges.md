# App permissions page
[https://developer.mozilla.org/en-US/Apps/Build/App_permissions](https://developer.mozilla.org/en-US/Apps/Build/App_permissions)

**Here is the list should be backup**
## **alarms**
   [Alarm](https://developer.mozilla.org/en-US/docs/Web/API/Alarm_API)	
Description: Schedule a notification, or schedule an application to be started.
```javascript
// This the date to schedule the alarm
var myDate  = new Date("May 15, 2012 16:20:00");

// This is arbitrary data pass to the alarm
var data    = {
  foo: "bar"
}

// The "honorTimezone" string is what make the alarm honoring it
var request = navigator.mozAlarms.add(myDate, "honorTimezone", data);

request.onsuccess = function () {
  console.log("The alarm has been scheduled");
};

request.onerror = function () { 
  console.log("An error occurred: " + this.error.name);
};
```	
## **contacts**
   [Contacts](https://developer.mozilla.org/en-US/docs/Web/API/Contacts_API)	
Description: Add, read, or modify contacts from the address book on the device and read contacts from the SIM.

## **settings**
   [Settings](https://developer.mozilla.org/en-US/docs/WebAPI/Settings) 

Description: Configure or read device settings.
## **sms**	
   [WebSMS](https://developer.mozilla.org/en-US/docs/Web/API/WebSMS_API)

Description: Send and receive SMS messages.
	
**contact exporter example:**
 [example](https://github.com/soapdog/firefoxos-sample-app-contact-exporter)