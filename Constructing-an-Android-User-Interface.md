
## Android application resources

Java code works very well for expressing the logic of your Android application.  However, other parts of your application are best represented outside of Java source code.  For instance, media such as images and sounds should be stored using the appropriate data file type (JPEG, MP3, etc.).  Display strings (such as the names of buttons and labels) should be declared externally to your Android application source code so that they can be modified (or translated into a different language) without having to recompile the application's source code.  Additionally, the visual layout of your Android application can be externalized (as XML) so that the layout can vary based on the device on which it runs.  (That is, your application can look different on a compact phone screen than it can on a large TV display.)
 
These "[resources](https://developer.android.com/guide/topics/resources/overview.html)" are described in files that reside under the `res` directory of your Android source code.  So-called _default_ resources should be used regardless of the device on which your app runs (or when there is not an available resource for the device) .  _Alternative_ resources are specific to a particular device configuration.  Alternative resources reside in a directory whose named corresponds to the device configuration.  For instance, the default directory for your application's UI layout is `res/layout`, but for a device with a landscape display, an application's UI layout would be loaded from `res/layout-land`.  There are several resource directories beneath `res` that the Android build system supports:
   * `animator` and `anim` define animations
   * `color` defines [color state lists](https://developer.android.com/guide/topics/resources/color-list-resource.html)
   * `drawable` contains [bitmap files](https://developer.android.com/guide/topics/resources/drawable-resource.html) such as PNGs, JPGs, and GIFs for your application
   * `mipmap` contains icon files for you application.  One of these files is displayed on the Android home screen to launch your app.
   * `layout` contains XML files that describe the visual layout of a portion (an "Activity") within your application
   * `menu` contains XML files that describe the menus available in your application
   * `raw` contains files (often binary) that can be loaded into your application
   * `values` contains simple XML files that consist of [simple values](https://developer.android.com/guide/topics/resources/more-resources.html) such as typed arrays, colors, dimensions, [strings](https://developer.android.com/guide/topics/resources/string-resource.html), and [styles](https://developer.android.com/guide/topics/resources/style-resource.html)
   * `xml` contains XML files (such as app configuration) that can be loaded into your application

The above directories define an application's standard resources.  A well-behaved Android application should also provide alternative resources to support different device screen densities and different (written) languages.  Alternate resources are specified in `res` directories that are appended with a "qualified".  For instance, `res/drawble-hdpi` contains bitmap files for for high-density screens.  You can also combine multiple qualifiers for a set of resources (`res/drawable-port-hdpi`).  The names of the files (and, thus, the resource names) must be the same as those in the default resource directories.  Some examples of qualifiers are:
   * Mobile country code (MCC) and mobile network code (MNC) that specify the countries and phone carriers that are supported by the phone.  (This information is gleaned from the SIM card.)
   * The locale (language and region) for which the Android device is configured (for example, "fr-rCA" for Canadian French).
      * These resources are used to [localize](https://developer.android.com/guide/topics/resources/localization.html) an Android application
   * Layout direction (to support left-to-right languages such as Arabic or Hebrew
   * The small possible width of the device's screen (regardless of device orientation)
   * [Screen size](https://developer.android.com/guide/practices/screens_support.html) (`small`, `normal`, `large`, or `xlarge`)
   * Screen Orientation (`port` for portrait or `land` for landscape)
   * UI mode (`car`, `desk`, `television`, `appliance`, or `watch`)
   * Android platform version

The `aapt` tool in the Android SDK generates a Java class named `R` (for "resources") that allows your application's source code to reference the resource.  There is a field in the `R` class for each type of resource (for example, `R.string`).  Each resource, in turn, has a field whose value is an integer constant (for example, `R.string.update`).  That is, the resource can be referenced from the `R` class by its _type_ (`string`) and its _name_ (file name or `android:name` attribute for simple values such as `string`).  Resources can also be referenced in XML files (for instance, if a `Button` defined in a `layout` XML resource has `text` that is defined in a `string` resource) as `@string/buttonText` (which would be `R.string.buttonText` in Java code).  Resource references may also be optionally prefixed with the package name of the `R` class: `com.example.R.string.buttonText` or `@com.example:string/buttonText`.

In addition to application-defined resources, the Android platform provides "system" resources that are accessible from the [android.R](https://developer.android.com/reference/android/R.html) class.  For instance, [R.color](https://developer.android.com/reference/android/R.color.html) contains a palette of standard colors for Android applications.

The [R.attr](https://developer.android.com/reference/android/R.attr.html) system resources contain, among other things, the resources for the applications style "theme".  When referencing these style resources in an XML files, you need to prefix the reference with a `?` instead of an `@`.  The below example overrides the `textColor` of the `EditText` widget that is inherited from the theme with the theme's `textColorSecondary` color.  

```XML
<EditText id="text"
    android:layout_width="fill_parent"
    android:layout_height="wrap_content"
    android:textColor="?android:textColorSecondary"
    android:text="@string/hello_world" />
```

### Localizing an Android application

Software (especially mobile apps) have a world-wide reach and should serve its users well regardless of where it is run or the spoken language of its users.  As such, Android applications can be [localized](https://developer.android.com/guide/topics/resources/localization.html) to the user's location and language ("locale") to provide an experience that is comfortable and familiar to the user.

With regards to translating text that is displayed to the user into multiple languages, make sure that there is always an entry for every resource string in the the default resource bundle.  If, at runtime, your app cannot locate a resource string for the current locale (or in the default resource bundle), your app will throw a runtime error and crash.  The easiest way to test for this situation is to run your application in an [emulator using a locale](https://developer.android.com/guide/topics/resources/localization.html#testing) for which you haven't provided translated strings.  All that being said, if you have default resources for all of your application's strings, you don't necessarily have to translate every string for a specific locale.  For instance, if you are localizing to Canadian English, you can just translate words like "optimize" to "optimise" and "theater" to "theatre".

Note that in some cases you may need to change the visual layout (UI) of your app in order to accommodate a different language.  Some languages have longer words and you may need to provide larger text fields, etc.  For instance, you may need a `res/layout-de/editor.xml` for German.  Recall that you can also programmatically enable and disable in the UI from your Java code using `context.getResources().getConfiguration().locale`.  That might be easier than declaring a different layout for the `Activity`.

## UI widgets

The [user interface of an Android application](https://developer.android.com/guide/topics/ui/overview.html) consists of visual components (subclasses of [android.view.View](https://developer.android.com/reference/android/view/View.html)) that are arranged visually by a container (subclasses of [android.view.ViewGroup](https://developer.android.com/reference/android/view/ViewGroup.html)).  A `ViewGroup` is a `View` that contains multiple `View`s.  Every `View` is contained inside a parent `ViewGroup`.

`View`s and `ViewGroups` may be created programmatically in Java code.  However, it is likely easier to describe the `View`s and `ViewGroup`s in your app's user interface declaratively in an XML file.  XML is likely easier to read than Java source code and it reinforces the separation between an application's visual presentation from the code that controls the application's behavior.  This separation also allows your application to have different layouts for different devices and screen sizes/orientations.  As such, declaring your user interface widgets in XML is the preferred method of describing an Android user interface.  The XML file should reside in the `res/layout` directory in your Android project.  The name of the XML file serves as the resource ID that is referenced in your Java code (`R.layout.`_filename_).  For instance, if you have an XML file named `res/layout/main_activity.xml` that describes the UI layout for your main `Activity`, you can references in your Java code as:

```Java
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main_activity);
}
```

The element and attribute names of Android UI XML purposefully mirror the class names and methods of `View`s and `ViewGroup`s.  The below XML creates a vertical `LinearLayout` that contains a `TextView` that displays "Hello, I am a TextView" and a `Button` that has the text `Hello, I am a Button`.  

```XML
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
              android:layout_width="match_parent"
              android:layout_height="match_parent"
              android:orientation="vertical" >
    <TextView android:id="@+id/text"
              android:layout_width="wrap_content"
              android:layout_height="wrap_content"
              android:text="Hello, I am a TextView" />
    <Button android:id="@+id/button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Hello, I am a Button" />
</LinearLayout>
```

Each `View` in a layout XML may have an `android:id` attribute that uniquely identifies the UI widget within the layout.  The syntax of the `id` when it is declared is something like `@+id/submitButton`.  The `@` means that the  attribute is an id.  The `+` means that it is an id declaration (not a reference to an already-existing id) and that the id should be added to the `R` class.  A `View`'s id is used to obtain a reference to that UI widget in Java code by invoking the `findViewById` method: `findViewById(R.id.submitButton)`.

Each XML element has two [required attributes](https://developer.android.com/guide/topics/resources/layout-resource.html), `layout_width` and `layout_height`, that specify the widget's width and height.  These dimensions may be specified as absolute values in [units](https://developer.android.com/guide/topics/resources/more-resources.html#Dimension) such as pixels (px), density-independent pixels (dp), scale-independent pixels (sp), 1/72nd of an inch "points" (pt), millimeters (mm), or inches (in).  There are also two, predefined values:
   * `match_parent` which sets the dimensions of this widget to fit within its parent widget
   * `wrap_content` which sets the dimensions of this widget to its preferred size to fit its content

Every `View` is contained within a rectangle whose position is relative to its parent.  Information about that rectangle is available via methods such as `getLeft`, `getTop`, `getWidth`, and `getHeight`.  In addition to those _actual_ dimensions, a `View` also has _preferred_ dimensions available from the `getMeasuredWidth` and `getMeasuredHeight` methods.  Every `View` may also be surrounded by "padding" that offsets its content on each of its four sides.  While `View`s don't have margins, `ViewGroup`s do.

### Built-in `ViewGroups`

The Android platform has several built-in `ViewGroups`
   * [LinearLayout](https://developer.android.com/guide/topics/ui/layout/linear.html) aligns all of its children in a single horizontal or vertical line
      * Each child of a `LinearLayout` may be assigned a `android:layout_weight` that determines how much space it should occupy.  If you've got a vertical `LinearLayout` and you want one child to take up all remaining space, set its `layout_height` to `0dp` and its `layout_weight` to `1`.
   * [RelativeLayout](https://developer.android.com/guide/topics/ui/layout/relative.html) positions its children relative to each other.  That is, one child may be to the "right" of or "below" another.
      * `RelativeLayout` is powerful enough that you can usually replace nested `LinearLayout`s with a `RelativeLayout`.
      * [RelativeLayout.LayoutParams](https://developer.android.com/reference/android/widget/RelativeLayout.LayoutParams.html) specifies all of the different kinds of children arrangements
         * Relative to a sibling with a given id: `layout_above`, `layout_alignLeft`, `layout_alignToLeftOf`, etc.
         * Relative to parent (`true` or `false`): `layout_alignParentTop`, `layout_alignParentRight`, `layout_alignCenterInParent`, etc.

When you have UI widget whose contents are dynamically generated, you should use a subclass of [AdapterView](https://developer.android.com/reference/android/widget/AdapterView.html)
   * An [Adapter](https://developer.android.com/reference/android/widget/Adapter.html) object converts data fetched from a source such as an array or database query into something that can be displayed in the `ListView`.  
      * An [ArrayAdapter](https://developer.android.com/reference/android/widget/ArrayAdapter.html) converts an array/list of objects into an `View` (which it expects to be a `TextView` unless you take additional steps) that can be displayed in an `AdapterView`.  Unless you override the `ArrayAdapter`'s `getView` will populate a `TextView` with the `toString` value of each object in the array/list.
      * A [SimpleCursorAdapter](https://developer.android.com/reference/android/widget/SimpleCursorAdapter.html) converts the results of a database query (a `Cursor`) to `View`s that are added to the `AdapterView`.
   * A [ListView](https://developer.android.com/guide/topics/ui/layout/listview.html) displays a scrolling list of content that is generated dynamically.
      * Because a `ListView` often displays a lot of data, there is a [ListActivity](https://developer.android.com/reference/android/app/ListActivity.html) that an `Activity` that contains a `ListView` with an `id of `android.R.layout.simple_list_item_1`.  The `onListItemClick` method of a `ListActivity` is invoked when an item in the `ListView` is clicked.
   * A [GridView](https://developer.android.com/guide/topics/ui/layout/gridview.html) is a lot like a `ListView` except that it displays its children is a left-to-right order within a number of columns of a certain width.

### Input Controls

Standard Android input controls are defined in the `android.widget` package and are arranged in a class hierarchy
   * `android.view.View`
      * `android.widget.ImageView` displays an image, such as an icon, loaded as a resource or from a content provider
      * `android.widget.ProgressBar` indicates the progress of some operation (which may have an indeterminate duration)
      * `android.widget.Space` provides visual space between components
      * `android.widget.TextView` displays text to user and, in some cases, lets the user (copy and) edit that text
         * `Button` text (with an optional image) that can be clicked
            * `CompoundButton` a button with two states (checked and unchecked)
               * `CheckBox` a button that is "on" or "off"
               * `RadioButton` a button that is either "on" or "off" and is contained within a `RadioGroup` in which only one radio button at a time may be "on"
               * `Switch` is a button that is either "on" or "off" that the user drags to toggle between the two
               * `ToggleButton` is a button that is either "on" or "off" that predates `Switch`
        * `Chronometer` a countdown (or "countup") clock
        * `EditText` displays text that can be edited
           * `AutoCompleteTextView` suggests completions in a drop down menu based on the text that the user types
           * `ExtractEditText` shows and manipulates extracted text from a full-screen input method
      * `android.view.TextureView` displays a content stream such as a video.  Because they are `View`s, `TextureView`s can be moved, transformed, edited, etc.
      * `android.view.ViewGroup` is a `View` that contains one or more "children" `View`s
         * `DrawerLayout` contains a "drawer" child that can be revealed from the left or right
         * `FrameLayout` displays a single child in its entire view
            * `BottomNavigationView` provides a top-level navigation bar at the bottom of the UI.  It contains menu items.
            * `CalendarView` displays a calendar and lets the user select a date
            * `CardView` provides rounded corners and an elevation
            * `DatePicker` lets the user select a date
            * `HorizontalScrollView` displays a large `View` with a horizontal scroll bar
            * `MediaController` displays the controls (play, pause, etc.) for a `MediaPlayer`
            * `PercentFrameLayout` lets you use percentages to describe the amount of space the child should occupy in the `FrameLayout`
            * `ScrollView` present a vertical scroll bar for displaying content that is larger than the container
         * `RecyclerView` provides a small view into a large data set.  UI widgets are "recycled" so that they do not need to be recreated (thus consuming additional system resources)
      * `ViewStub` used to lazily "inflate" layout resources at runtime.  When its `inflate` method is invoked, the `ViewStub` is replaced in its parent with the `View` referred to by the `ViewStub`'s `layout` attribute.

Input Controls are UI widgets that gather input of some sort from the user.  Each control is contained in a `ViewGroup`.
   * A [Button](https://developer.android.com/guide/topics/ui/controls/button.html) can be pressed ("clicked") by the user to perform some action.  Buttons can have display text and/or an icon (an `ImageButton`).  You can specify which code is invoked with a button is pressed in one of two ways:
      * In the `Button`'s XML description, you set the value of the `Button`'s `android:onClick` attribute to be the name of a method on the `Button`'s containing `Activity`.  This method must be `public`, have a `void` return value, and take a single `View` parameter.  At runtime, the `Button` object will be delivered to that method as the `View` argument.
      * In Java source code (likely your `Activity`), you can register a `OnClickListener` on the `Button` by invoking its `setOnClickListener` method.
   * A [CheckBox](https://developer.android.com/guide/topics/ui/controls/checkbox.html) displays a boolean value that is either "on" or "off".