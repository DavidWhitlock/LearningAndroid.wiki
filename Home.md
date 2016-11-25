Welcome to the LearningAndroid wiki!

Where do I know?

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