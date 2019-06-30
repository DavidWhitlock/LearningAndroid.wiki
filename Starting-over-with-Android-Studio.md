I spent a lot of time trying to start with Android running in plain-old IntelliJ.  But I ran into problems with the JDK.  So, I decided to start over from scratch with Android Studio following the [Android Tutorial](https://developer.android.com/training/basics/firstapp/creating-project).  Android Studio makes it much easier to get the Android SDK.

So, I installed Android Studio and created a first project.  When I went to [run it](https://developer.android.com/training/basics/firstapp/running-app), I installed a new `Pixel 2 API 29` device.  However, when I run it I get an "Cannot find AVD System Path.  Please define ANDROID_SDK_ROOT" error.  And, dammit, there was some error message that popped up at the end of installing Android Studio.  I clicked "Next" before I noticed it.  So, maybe my installation is borked.  I wonder if this has something to do with the fact that I installed the Android SDK in another location.  I think it's time to nuke and pave and start over.

I blew away my Android SDK installations in `~/Library/Android` that was installed by Android Studio and the SDK installation that I created a long time ago.  I also blew away `~/AndroidStudioProjects` so I could start my project over again.  That seemed to do the trick!



