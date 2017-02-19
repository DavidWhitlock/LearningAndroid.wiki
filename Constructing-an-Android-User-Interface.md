The [user interface of an Android application](https://developer.android.com/guide/topics/ui/overview.html) consists of visual components (subclasses of [android.view.View](https://developer.android.com/reference/android/view/View.html)) that are arranged visually by a container (subclasses of [android.view.ViewGroup](https://developer.android.com/reference/android/view/ViewGroup.html)).  A `ViewGroup` is a `View` that contains multiple `View`s.

`View`s and `ViewGroups` may be created programmatically in Java code.  However, it is likely easier to describe the `View`s and `ViewGroup`s in your app's user interface declaratively in an XML file.  XML is likely easier to read than Java source code and it reinforces the separation between an application's visual presentation from the code that controls the application's behavior.  This separation also allows your application to have different layouts for different devices and screen sizes/orientations.  As such, declaring your user interface widgets in XML is the preferred method of describing an Android user interface.  The XML file should reside in the `res/layout` directory in your Android project.  The name of the XML file serves as the resource ID that is referenced in your Java code (`R.layout.`_filename_).  The element and attribute names of Android UI XML purposefully mirror the class names and methods of `View`s and `ViewGroup`s.  The below XML creates a vertical `LinearLayout` that contains a `TextView` that displays "Hello, I am a TextView" and a `Button` that has the text `Hell, I am a Button`.  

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

Each XML element has two [required attributes](https://developer.android.com/guide/topics/resources/layout-resource.html), `layout_width` and `layout_height`, that specify the widget's width and height.  These dimensions may be specified as absolute values in [units](https://developer.android.com/guide/topics/resources/more-resources.html#Dimension) such as pixels (px), density-independent pixels (dp), scale-independent pixels (sp), 1/72nd of an inch "points" (pt), millimeters (mm), or inches (in).