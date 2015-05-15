[https://developer.mozilla.org/en-US/Apps/Build/App_permissions](https://developer.mozilla.org/en-US/Apps/Build/App_permissions)

Manifest permission| API name | Description | Minimum app type required	| access property | Platform
----|-----|-----|-----|-----|----
settings | [Settings](https://developer.mozilla.org/en-US/docs/WebAPI/Settings) | Configure or read device settings.| internal (certified) | readonly or readwrite |	FxOS 1.0.1
sms	|[WebSMS](https://developer.mozilla.org/en-US/docs/Web/API/WebSMS_API)|Send and receive SMS messages.	|internal (certified)	|none	|FxOS 1.0.1, 1.1 


Manifest permission	|API name	|Description	|Minimum app type required	|access property|	Default granted	|Platform/version supported 
----|-----|-----|-----|-----|----|-----
alarms	|[Alarm](https://developer.mozilla.org/en-US/docs/Web/API/Alarm_API)	|Schedule a notification, or schedule an application to be started.	|hosted	|none|	Allow	|FxOS 1.0.1
contacts	|[Contacts](https://developer.mozilla.org/en-US/docs/Web/API/Contacts_API)	|Add, read, or modify contacts from the address book on the device and read contacts from the SIM.	|privileged	|readonly, readwrite, readcreate, or createonly	|Prompt for all installed App types.	|FxOS 1.1 Firefox Android 18

**contact exporter example**:
 [example](https://github.com/soapdog/firefoxos-sample-app-contact-exporter)
