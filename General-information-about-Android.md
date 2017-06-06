# What is Android?

The Android operating system leverages the Linux kernel and runs applications in a virtual machine that is customized to the memory and computing constraints of a mobile device.  By design, Android treats all code on the device equally, regardless of who provides it.  That is, the device vendor's applications (home screens, etc.) can be replaced with applications developed by others, thus allowing the device's user to completely customize his or her experience.

The Android platform is made up of three primary parts:
   * Device hardware:  Android supports a wide variety of hardware types and providers and, while it remains agnostic, it can take care of some vendor-specific hardware features to provide better performance.
   * Android Operating System: Android's operating system is built using the Linux kernel and provides access to device resources such as GPS, camera, Bluetooth, telephony, and network connections
   * Android Application Runtime: Android applications are usually implemented in Java and run on the Dalvik VM.  The Android Runtime (ART) runs in the same security context as applications (the "Application Sandbox"), but is implemented in native code and is provided as part of the Android platform.  Applications have access to a private part of the device's file system.
      * Applications may be pre-installed by the device manufacturer or may be installed by the user.  

## What is the Open Handset Alliance?

The [Open Handset Alliance](http://www.openhandsetalliance.com/) is an consortium of firms that provide mobile device hardware, software, and networks.  Their best-known product is Android, an open-source platform for mobile devices, that aims to provide a standard platform on which applications can be developed to make full use of mobile devices and their services.  Because it is open-source, the Android platform can evolve quickly to support new types of hardware and applications.

## What is Google Play?

## What is an Android application made of?

An Android application is made of up
   * "[Activities](https://developer.android.com/guide/components/activities/index.html)" that perform a single, user-focused task.  An Activity almost always has a visual user interface associated with it.  One Activity in an application is designed as the applications "entry point", the activity that is initially displayed to the user.
   * "[Services](https://developer.android.com/guide/components/services.html)" that run in the background and provide operations to one or more applications.  Services may run in their own processes or in an application's process.  A component must "bind" to a service before it can invoke the service's methods via RPC.
   * A "[Broadcast Receiver](http://www.vogella.com/tutorials/AndroidBroadcastReceiver/article.html)" that allows an application to receive events that are broadcast by the operating system or another application
   * An "[Android Manifest](https://developer.android.com/guide/topics/manifest/manifest-intro.html)" file (AndroidManifest.xml) that provides configuration information about and requirements for the application.  It defines the application's activities, services, broadcast receivers, and other metadata.

## How does security work in an Android application (and between applications)?

Android's [security model](https://source.android.com/security/) balances users' need to protect their personal information with enabling them to share information with the outside world.  The platform itself (and applications) can be updated via Google Play when critical security issues have been addressed.  When an applications needs ability to do something that it is not able to do (such as accessing a phone's camera), it must ask permission of the user.

The Android platform consists of several layers of software, each of which provides different services and levels of trust.  Each layer assumes that the layers below it are secure.
   * Applications (your code resides here)
   * Android Frameworks (Content provides, View System, and Managers such as the location and notification services)
   * Native Libraries (Audio and other media, Graphics/OpenGL, SQLite, SSL, and WebKit) and Android Runtime (Core libraries and Dalvik VM)
   * [HAL](https://source.android.com/devices/halref/) (Hardware Abstraction Layer) provides access to things like the device's speakers, microphone, camera, and attached external storage
   * Linux Kernel provides device drivers and power management
      * The Kernel also provides a user-based permissions model, process isolation, secure inter-process communication (IPC), and the ability to remove unneeded portions of the kernel that might become insecure
      * User-based isolation ensures that one user can't access another user's protected information or excessively consume system resources to deny service to another user
      * Each Android application runs as it own user and executes in its own OS process.  Therefore, each application runs in a "sandbox" that is enforced using the Linux kernel's user isolation capabilities for gating access to the file system and memory.
         * Note that this sandbox extends to native code in addition to code running in the Dalvik VM
      * Many Android devices allow themselves to be "rooted" so that some code can be run as the root user or with root permissions.  While this is insecure, rooting can be necessary while debugging some applications and libraries.
         * To prevent sensitive user information from being discovered when a device is stolen, many devices supported file system encryption that can only be unencrypted by someone who knows the device password
         * Version 7.0 of Android added the ability for individual files to be encrypted with different keys

The Android platform provides access to sensitive information and capabilities via APIs that are protected by a permissions model.  Examples of these capabilities include camera functions, location (GPS) data, telephony, and network and data connections.  In its Android Manifest, an application specifies the permissions that it requires to perform its work.  When the application is installed, the user can review those permissions and choose to grant or deny the application the abilities it requests.  Note permission granting is an all-or-nothing proposition; a user cannot grant an application some permissions and deny others.  If an applications attempts to perform an operation that requires a permissions that it did not declare in its manifest, a run-time error is issued and the operation is not performed.  The Android platform supports a number of [built-in permissions](https://developer.android.com/reference/android/Manifest.permission.html).  Applications may also define their own permissions that must be granted to other applications that want to use their services.

Android provides several facilities for secure inter-process (inter-application) communication (IPC):
   * Tradition UNIX capabilities such as sockets, file system, and OS signals
   * [Binder](https://developer.android.com/reference/android/os/Binder.html), a remote object API that is implemented using a custom device driver
      * The interface for the remote object is specified using AIDL, the [Android Interface Definition Language](https://developer.android.com/guide/components/aidl.html).  Android provides tools that will generate the code necessary to convert the AIDL into data primitives that can be passed between OS processes (Android apps).
         * The remote interface is defined as a Java interface in a file with the `.aidl` extension.  When the Android project is built, a Java class that extends `IBinder` is generated based on the interface description
         * The remote object is exposed in a `Service` when it is bound (the `Service`'s `onBind` method is invoked)
         * You can pass objects that implement the =Parcelable= through remote interfaces.  It looks a lot like Java serialization.
      * Remember that Binder calls can come at any time and may be in your process's local thread pool (if the Binder is invoked from your local process) or in a thread pool that is dedicated to executing Binder calls that originated from a different process (that is, remote calls to your service).  Multiple remote calls may execute concurrently, so make sure that your code is thread-safe.
      * Note that exceptions thrown by the service implementation are not propagated back to the caller.
   * Services
   * [Intents](https://developer.android.com/guide/components/intents-filters.html) are simple message objects that express the "intent" that your application wants to do something.  It is up to the Android operating (?) system to locate a service that can fulfill the intent.  Intents can also be used to broadcast system-wide (across all applications) information.
      * An `Activity` (a single screen in an app) or a background `Service` (although, these days, `JobScheduler` is a better choice) can be launched via an `Intent`.  An `Intent` can be broadcast to any listening `BroadcastReceiver`.  
      * When switching between screens in an application, you'd most likely use an _explicit intent_ because you know the name of the activity or service that you want to start.
      * _Implicit intents_ are used when you don't know exactly which code will handle the intent.  An implicit intents is a general request to have an operation performed.
         * The Android system locates suitable destinations for the intent by examining the _intent filters_ specified in the manifest file of the apps installed on the device.
            * If, at runtime, there is no application or service that can handle the implicit intent, the sending app crashes.  Before it sends the intent, your application can check to see if the intent can be handled by the `resolveActivity` method on the `Intent`.
            * If an intent cannot be resolved on the device, it is good practice to disable the functionality in the application that sends the intent.
            * You can also display a dialog that allows the user to explicitly choose which application receives an intent by invoking `createChooser` on the `Intent` class.
            * Your application can also use the `PackageManager` class to discover the exact activities that can handle an `Intent`.
            * Recall that all apps have an entry in their manifest file that describe an activity with intent file with an action of `android.intent.action.MAIN` and a category of `android.intent.category.LAUNCHER`.
               * The Home app populates the app launcher by finding all activities with an intent filter that specify `MAIN` and `LAUNCHER`.
         * Note that to ensure security, apps should always use an explicit intent when starting a service.  If a service attempts to bind itself with an implicit intent, a runtime exception will be thrown.
      * Each `Intent` is made up of several pieces of data:
         * An _action_ (such as "view" or "edit") 
            * There are numerous predefined actions.  If you define your own (they are just strings), be sure to prefix them with your app's package name to ensure that they are unique.
         * A URI that represents the Intent's _data_.  The intent can also express the MIME type of the data.
         * Explicit intents specify the _name of the component_ (represented as a `ComponentName`) to which they should be delivered
         * An optional _category_ that provides hints about the kinds of component that should receive the intent
         * Optional _extras_ key/value pairs.  For instance, you can specify the recipient of an email (the "To") with the `EXTRA_EMAIL` extra key.
         * Optional _flags_ that instruct the Android system how to launch an activity.
      * An intent is expressed by invoking the `startActivity` method of a `Context` object.  Note that `Activity` is a subclass of `Context`.
      * An `Activity` can return a result back to the activity that launched it (by invoking the `startIntent` method)
        * The invoked `Activity` can override its `finish` method to call the `setResult` method which returns information back to the calling activity via an `Intent`
        * Presumably, this functionality could be used to launch an activity to select some piece of data.  In the finish method, the selected data would be placed in the "result" intent. 
   * A [Content Provider](https://developer.android.com/guide/topics/providers/content-providers.html) is a store of _data_ that resides on the device and provides access to data that might be of interest to multiple applications.  The canonical example of a content provider is the "contacts" provider that provides access to the user's address book.
      * If you application merely needs access to (its own) persistent data, it can use an [SQLiteDatabase](https://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.html)
      * The Android platform provides a number of [built-in content providers](https://developer.android.com/reference/android/provider/package-summary.html) that have public "contracts" that specify the data made available by the providers and constants for intents related to the activities that operate on the adata: 
         * [AlarmClock](https://developer.android.com/reference/android/provider/AlarmClock.html): Intent actions and extras for interacting with an alarm clock activity
         * [CalendarContract](https://developer.android.com/reference/android/provider/CalendarContract.html) provides the contract for the data store of calendar activity
         * [ContactsContract](https://developer.android.com/reference/android/provider/ContactsContract.html) provides the contract for the data store of contacts
         * [MediaStore](https://developer.android.com/reference/android/provider/MediaStore.html) provides the contracts for various types of media (audio, images, video, etc.) that can be stored on the device or remotely
         * [Settings](https://developer.android.com/reference/android/provider/Settings.html) provides the contract for the Android device settings (airplane mode, battery, etc.)
         * [Telephony](https://developer.android.com/reference/android/provider/Telephony.html) provides the contract for accessing phone voice and SMS services
      * In many cases, your application can rely on pre-defined content providers.  However, you might need to implement a custom content provider to support use cases such as:
         * Custom search suggestions
         * Providing your application's data to other applications and widgets
         * Copy and pasting complex (application-specific) data between your application and another application
      * Content Providers ensure [secure access](https://developer.android.com/guide/topics/providers/content-provider-basics.html#Permissions) to this shared data by specifying which permissions the user needs to grant an application that uses a content provider
         * Unless the content provider's application explicitly defines which permissions are required to access its data, the content provider will only be accessible to its own application
         * Recall that an application that wishes to use content provided by another application 
         * Recall that the user grants permissions to an application (including permission to access the content provided by another application) when the application is installed

Google provides Google Mobile Services, cloud-based security services for Android applications, that are available on many Android devices.
   * Google Play is a marketplace in which Android developers can provide their applications to users and from which users can discover and install applications.  Google Play also provides licensing and security scanning services to increase the level of trust users have in applications in the marketplace.
   * Application services that provide secure storage backup and [push messaging](https://firebase.google.com/docs/cloud-messaging/) in the cloud.
   * Various services for detecting intrusion onto the device, blocking the installation of harmful applications, etc.

## What are the various versions of Android?  What is versioned?

Each major release of the Android mobile operating system receives its own top-level version number and a codename.  The codenames are alphabetically ascending "things that are sweet".  There is also an API version number associated with each release of the operating system.

https://en.wikipedia.org/wiki/Android_version_history

| Codename           | Version     | API version |
| ------------------ | ----------- | ----------- |
| Froyo              | 2.2 - 2.2.3 | 8           |
| Gingerbread        | 2.3 - 2.3.7 | 9 - 10      |
| Honeycomb          | 3.0 - 3.2.6 | 11 - 13     |
| Ice Cream Sandwich | 4.0 - 4.0.4 | 14 - 15     |
| Jelly Bean         | 4.1 - 4.3.1 | 16 - 18     |
| KitKat             | 4.4 - 4.4.4 | 19          |
| Lollipop           | 5.0 - 5.1.1 | 21 - 22     |
| Marshmallow        | 6.0 - 6.0.1 | 23          |
| Nougat             | 7.0 - 7.1.1 | 24 - 25     |

Once a version of the Android operating system is no longer supported by Google and the Open Handset Alliance, it is considered "obsolete".

Each device supports a particular version of the Android operating system.

# What is the lifecycle of an Android application?

## What software do I need to develop an Android application?

### What is the Android SDK?  What does it include?

The [Android Software Development Kit](https://en.wikipedia.org/wiki/Android_software_development) contains the necessary tools and documentation to develop Android application: Java libraries that provide functionality equivalent to that available on the device, a debugger, handset emulators, tutorials, and other information.  The Android SDK contains (development) platform-specific code and supports development on Linux, Mac OS, and Windows.

The Android Debug Bridge 

### What are the Android "build tools" and what do they provide?


## What kinds of files are produced during Android development?  What do they do?

A .apk file is