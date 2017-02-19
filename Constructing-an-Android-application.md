Information about `Activities` and the non-visual building blocks of an Android application

### Responding to device configuration changes while your application is running

While many device configurations (device pixel density, for instance) remain constant over the lifetime of your application, there are some device configurations (such as device orientation and keyboard availability) that [may change while your application is running](https://developer.android.com/guide/topics/resources/runtime-changes.html).  In that case, the currently running `Activity` is restarted and an updated device configuration is made available to your application with the appropriate resources.  (The act of restarting simply invokes the `Activity`'s `onDestroy` method followed by its `onCreate` method.)