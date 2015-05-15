Research timer API

Options:

Alarm API (OS API):
 <p>The Alarm API allows applications to schedule actions to be run in the future. </p>
 <p>
Here is the link to the alarm app in firefox os which includes repeating alarms: https://github.com/mozilla-b2g/gaia/blob/master/apps/clock/js/alarm.js</p>  

    
    

 <p><h5>https://wiki.mozilla.org/WebAPI/AlarmAPI</h5></p>
 <p><h5>https://developer.mozilla.org/en-US/docs/Web/API/MozAlarmsManager</h5></p>
 <p><h5>https://developer.mozilla.org/en-US/docs/Web/API/Alarm_API#Permissions_for_the_Alarm_API</h5></p>
 <p><h5>https://developer.mozilla.org/en-US/Apps/Build/User_notifications/Using_Alarms_to_notify_users</h5></p>
    

Example:
Source: http://stackoverflow.com/questions/24632762/firefox-os-alarm-to-wake-up-closed-app  


Here's some simple code that adds and responds to an alarm (from app-days-dhaka).
```javascript

var request = navigator.mozAlarms.add(new Date((+new Date()) + 30000), 'ignoreTimezone', {  
  type: 'yolo'  
});  

console.log('setting to', new Date((+new Date()) + 30000) + '')  

request.onsuccess = function() {  
  console.log('success');  
}  
  
request.onerror = function() {  
  console.error('err');  
}  

navigator.mozSetMessageHandler('alarm', function() {  
  console.log('alarm');  
  launchSelf();  
});  

function launchSelf() {  
  var request = window.navigator.mozApps.getSelf();  
  request.onsuccess = function() {  
    if (request.result) {  
      request.result.launch();  
    }  
  };  
}  
```

Open the app (this will set the alarm), then close the app immediately (via long press on home). After 30 seconds the app will open again automatically.  





The following will probably not be useful considering we aren't always connected to web.

Window Timers (Web API):
 <p>Calls a function or executes a code snippet repeatedly, with a fixed time delay between each call to that function. Returns an intervalID </p>
 <p><h5>https://developer.mozilla.org/en-US/docs/Web/API/WindowTimers/setInterval</h5></p>

