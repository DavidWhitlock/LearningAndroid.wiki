Build an "Android demo" app:
   * Displays all of the Java system properties to see what an Android application knows about.  For instance, which user does the app run as?
   * Localizing display strings into a different language
   * Displays differently on different device sizes
   * Displays [resource configuration](https://developer.android.com/reference/android/content/res/Configuration.html) information for the device that the app runs on
      * Maybe also information from the `Environment` class such as the location and contents of the data directory.
   * A [ListView](https://developer.android.com/guide/topics/ui/layout/listview.html) that displays a dynamically-generated list of data (Fibonacci numbers or something)

Build a "CS410J app":
   * Demonstrate implicit `Intents` by writing an app that views CS410J URLs like the PDF slides and perhaps emails me.  Perhaps use `PackageManager` to display all of the applications that can handle an implicit intent.
   * Interact with the calendar content provider to create calendar events for each class.  Perhaps reminders of when assignments are due.

What would be a good example of a service that _receives_ an implicit intent?  Maybe a simple twitter-like service than can respond to an `ACTION_SEND` intent?

A simple app for managing a `FamilyTree` in which you can select people, view their details, and edit their details.  This might be a good example of the task back stack.  We could also store the application's data in an SQLite database.

