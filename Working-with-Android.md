Welcome to the LearningAndroid wiki!

## What do I know?

I created a new Maven project using the [akquinet](https://github.com/akquinet/android-archetypes) Maven archetype:

```
mvn archetype:generate \
  -DarchetypeArtifactId=android-quickstart \
  -DarchetypeGroupId=de.akquinet.android.archetypes \
  -DarchetypeVersion=1.0.11
```

But when I ran `mvn package`, it blew up with

```
[WARNING] Error injecting: com.jayway.maven.plugins.android.phase01generatesources.GenerateSourcesMojo
java.lang.NoClassDefFoundError: Lorg/sonatype/aether/RepositorySystem;
```

As it turns out, the version of the [Android Maven Plugin](http://simpligility.github.io/android-maven-plugin/) that is used in the archetype (3.6.0) [does not work with version of Maven after 3.1](http://stackoverflow.com/questions/19174392/failed-to-execute-goal-com-jayway-maven-plugins-android-generation2).  Yeah, that archetype is pretty old (2014) and since I really don't know what I'm doing, I think I'll take a step back and start with something simpler.

Okay, continuing on, I downlowned the [helloflashlight](https://github.com/simpligility/android-maven-plugin/tree/master/src/test/projects/helloflashlight) sample application from the `android-maven-plugin`.  Before it would work, I needed to [download the Android SDK](https://developer.android.com/studio/index.html).  I downloaded version 24.4.1 of the SDK for Macintosh.

When I went to run `mvn package`, I got an error saying

```
Invalid SDK: Platform/API level 19 not available.

```

So, I ran the following as suggested:

```
android update sdk --no-ui --obsolete --force
```

It downloaded a whole bunch of old Android SDKs and put a lot of stuff on my hard drive.  So, I deleted the SDK and started over from the zip file.  I opened up the Maven project in IntelliJ and used IntelliJ to launch "Android SDK Package Manager" to get the SDK packages that I needed.  In this case, I installed the obsolete revision 19 of the Android build tools.

Taking a further step back, I'm learning about the Android emulator, [what it does](https://developer.android.com/training/basics/firstapp/running-app.html), and [how it does it](https://developer.android.com/studio/run/emulator.html).  It appears that no emulators are installed/enabled by default, so I ran the Android Virtual Device Manager application using `android avd`.  I looked in the "Device Definitions" section and decided to create clone a "Nexus S by Google" emulator.  (By the way, the AVD Manager keeps crashing on me with [this stack trace](http://stackoverflow.com/questions/35321543/unable-to-run-android-virtual-device-manager-android-avd-getting-nullpointerex).)  I can create the Nexus S emulator, but I can't start  it because it fails with this message:

```
emulator: ERROR: x86 emulation currently requires hardware acceleration!
Please ensure Intel HAXM is properly installed and usable.
CPU acceleration status: HAXM is not installed on this machine
```

Ugh.  It looks like the [current version of HAXM is not support of Mac OS](http://stackoverflow.com/questions/39739984/intel-haxm-6-0-4-not-compatible-with-macos).  I downloaded the last [supported version (6.0.3) from Intel](https://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager) and installed it by running the dmg.  That seemed to work and the emulator is now running.

Now that the emulator has been installed, the `mvn android:emulator-start` goal brings up the emulator after I added the following configuration to the `android-maven-plugin` in the `pom.xml`.  (Although, the goal always seems to time out, though.  I don't know if that's a problem.)

```
          <emulator>
            <avd>AVD_for_Nexus_S_by_Google</avd>
            <wait>60000</wait>
          </emulator>
```

Now that the emulator is running, I can run `mvn android:deploy` and see that the "helloflashlight" application is, indeed, installed on the emulated device.  (I had to remember to look in the "apps" section on the device.)

Next, I want to get the [code building on Travis CI](https://docs.travis-ci.com/user/languages/android/).  Getting Travis to work with this project was a bit of an adventure.  Much like Travis's Maven support, it's Android support out of the box installs older versions of the SDK components.  Luckily, with the help from some searches, I was able to figure out the [trick to configuring Travis to use the latest SDK components](https://github.com/travis-ci/travis-ci/issues/6040#issuecomment-219367943).

Now that I've got an automated build, I want to figure out how to write tests for Android.  I watched [this video](https://youtu.be/vdasFFfXKOY) and here's what I learned.  For their sample app (which is [available on GitHub](https://github.com/googlecodelabs/android-testing)), they use MVP because you can separate the parts of the application and test them independently.  They talked about "hermetic testing" that run in a stable environment with a minimum amount of external dependencies (network, storage, sensors, remote services, etc.) so that tests aren't considered "flakey".  The Gradle plugin provides "flavors" that create mock versions of external dependencies.  There is an `Injection` class that looks like a Guice provider.  The mock flavor lets you do testing during development (especially concurrent development -- the back-end service can be developed in parallel with the front-end consuming code) and the production flavor is for end-to-end testing.  There is also a [code labs](https://codelabs.developers.google.com/codelabs/android-testing/index.html?index=..%2F..%2Findex#0) tutorial for Android testing.
   * Unit tests are for business logic and should not depend on code that requires the Android runtime environment
      * The "mockable android jar" provides the Android platform API with no implementations.  This allows you to use mockito to mock these interfaces.  This allows you to do test-driven development for the business logic of your Android applications.
   * "Unit Android Tests" are integration tests that run on an Android emulator in the Android runtime (but not the UI elements)
   * Espresso is used to test UI elements using a fluent API.  Obviously, these tests must run on an Android emulator.
      * Running on emulators in the Cloud let you exercise your code on a number of Android devices.
      * The Espresso is expressed from the user's point of view, not the the Android API's.  It only has a couple of abstractions like "Views" and "Windows".
      * You find a "view", perform an "action", and then check that some state is as expected.  Leverage's JUnit's `@RunWith` and `@Rule` features.
      * Espresso takes care of all of the synchronization.  Your tests don't need to loop until a UI element is available or action has been performed. 
   * The Performance Testing Harness leverages a test listener that captures performance-related statistics while your test runs.
      * Leverages some custom JUnit `@Rule` to enable instrumentation
      * Makes it easy to automate performance testing and test performance improvements
      * There are [Android Performance Testing code examples](https://github.com/googlecodelabs/android-perf-testing)

Perhaps I should take the [Android testing templates](https://github.com/googlesamples/android-testing-templates), play with them and see if I can get them working with the Maven Plugin so that I can create an archetype.  So, I [forked the repository](https://github.com/DavidWhitlock/android-testing-templates) and tried to build it.

```
./gradlew app:connectedAndroidTest
```

and got

```
FAILURE: Build failed with an exception.

* What went wrong:
A problem occurred configuring project ':app'.
> A problem occurred configuring project ':module-android-library'.
   > You have not accepted the license agreements of the following SDK components:
     [Android Support Repository].
     Before building your project, you need to accept the license agreements and complete the installation of the missing components using the Android Studio SDK Manager.
     Alternatively, to learn how to transfer the license agreements from one workstation to another, go to http://d.android.com/r/studio-ui/export-licenses.html
```

After reaching [this page](https://developer.android.com/studio/intro/update.html#download-with-gradle), opened up the SDK manager with the `android` command, and installed the "Android Support Repository" from the "extras" section after accepting the license.  It looks like `extra-android-support` [is available in Travis](https://docs.travis-ci.com/user/languages/android/#Pre-installed-components), but I should explicitly call it out in the `.travis.yml`.

The `gradle` command got much further and ended up failing because it couldn't find an emulator to attach to.  That makes sense.  So, I started the emulator and the gradle command completed successfully after running some tests.

```
$ emulator -avd AVD_for_Nexus_S_by_Google
```

Next, I want to get the `android-testing-templates` project running in Travis CI.  So, I copied the `.travis.yml` that I had built for the `LearningAndroid` repository and got to work.  It took me a while to figure out how to get Travis to build from a sub-directory of the checkout, but [eventually I got it](https://travis-ci.org/DavidWhitlock/android-testing-templates).  I unexpectedly had to add `extra-android-m2repository` ([thanks to this page](https://github.com/codepath/android_guides/wiki/Setting-up-Travis-CI)).

The next hurdle I'm facing is to get the Android emulator running in Travis.  The `android create avd` command that was referenced on Travis' Android page did not work with the newer version of Android that I installed.  So, I attempted to the following command that worked on my laptop:

```
android create avd --force --name test --target android-25 --abi google_apis/x86_64
```

but I got

```
Valid ABIs: no ABIs.
Error: Invalid --abi x86_64 for the selected target.
```

Sure enough, that target doesn't have an ABIs on Travis (I know this because I added an `android list` to the Travis build):

```
id: 9 or "android-25"
     Name: Android 7.1.1
     Type: Platform
     API level: 25
     Revision: 2
     Skins: HVGA, QVGA, WQVGA400, WQVGA432, WSVGA, WVGA800 (default), WVGA854, WXGA720, WXGA800, WXGA800-7in
 Tag/ABIs : no ABIs.
```

Hmm.  I might not be the only person to have this kind of problem:
   * https://github.com/OneBusAway/onebusaway-android/issues/720#issuecomment-263402921
   * https://github.com/travis-ci/travis-ci/issues/6122

So, I'm trying to roll back to an earlier version of Android that will work with Travis.  [This Travis configuration](https://github.com/barbeau/android-maps-utils/blob/master/.travis.yml) gets as far as creating a running emulator.  But I can't get the tests to run and it's hard to tell if it's something in Travis or something with the tests (they didn't run on that emulator on my laptop, either).

I think I'll take a step back and find a Travis job that does appear to [run Android integration tests with the emulator successfully](https://travis-ci.org/box/box-android-share-sdk) and see if I can clone that.  Wait!  There actually was a [successful build in Travis](https://travis-ci.org/DavidWhitlock/android-testing-templates/builds/182960707).  Then the subsequent build (which I think was Travis testing the merge of the pull request) failed.  Is it flakey?  I'll try running it again.  It failed.  I'll try re-running the build that passed to see if it passes again.

### Debugging Android applications

The [logcat](https://developer.android.com/studio/command-line/logcat.html) tool can be used to view the log file of an Android emulator.  Your application can write to the log using the [Log](https://developer.android.com/reference/android/util/Log.html) API.