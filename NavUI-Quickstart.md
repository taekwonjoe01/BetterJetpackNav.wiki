# NavUI Wiki
This Library creates a Better Jetpack Navigation Experience. Many features are added that most applications will desire at some point. 

This library creates 3 different types of Navigation Activity that a client activity can utilize to jump-start their application development:
-Side Navigation (With a Navigation Drawer)
-Bottom Navigation
-No Navigation

Each of these are flexible, can be extended, overridden, and styled 100% by client Activities. 

## Why use Navigation Activity?
You define "screens" as Fragments. You want your Screens to make tweaks to the Navigation View or Toolbar at runtime that **only** applies to that screen. You want these tweaks to be persisted with the lifecycle of that screen. You don't want to think about it! 

You want to make these customizations either in xml (Navigation Graph) or at runtime. 

You want these runtime changes to automatically persist through lifecycle events (like navigations to other screens or rotations).

## Getting Started
### Project Theming
For all types of navigation UI, you should set your theme to inherit `BaseNavUiTheme` so you don't have a duplicative Toolbar. Android projects default to setting a supportActionBar in your activity unless you unset it in the theme.

Here's a quick-start theme setup you can use:
```
    <style name="BaseSampleTheme" parent="BaseNavUiTheme">
        <!--Below are examples to change the Toolbar action menu style. You can only do this here and not at runtime (for some stupid ass reason)-->
        <item name="actionMenuTextAppearance">@style/ActionMenuTheme</item>
        <!--For some stupid ass reason, this changes the menu items ONLY if they're in the toolbar-->
        <item name="actionMenuTextColor">@android:color/holo_green_light</item>
        <!--For some stupid ass reason, this is the only way to change the menu items textappearance-->
        <item name="android:itemTextAppearance">@style/ActionMenuTheme</item>
        <!--For some stupid ass reason, this is the only way to change the menu icon colors...-->
        <item name="android:colorControlNormal">@android:color/holo_red_dark</item>
    </style>
    <style name="SampleSideNavTheme" parent="BaseSampleTheme">
        <!--Some styling is done in the OnCreate of the activity, to show how to do some of that.-->

        <!--Below are examples to change the Toolbar action menu style. You can only do this here and not at runtime (for some stupid ass reason)-->
        <item name="actionMenuTextAppearance">@style/ActionMenuTheme</item>
        <!--For some stupid ass reason, this changes the menu items ONLY if they're in the toolbar-->
        <item name="actionMenuTextColor">@android:color/holo_green_light</item>
        <!--For some stupid ass reason, this is the only way to change the menu items textappearance-->
        <item name="android:itemTextAppearance">@style/ActionMenuTheme</item>
        <!--For some stupid ass reason, this is the only way to change the menu icon colors...-->
        <item name="android:colorControlNormal">@android:color/holo_red_dark</item>
    </style>
    <style name="SampleBottomNavTheme" parent="BaseSampleTheme">
        <!--Some styling is done in the OnCreate of the activity, to show how to do some of that.-->

        <!--Below are examples to change the Toolbar action menu style. You can only do this here and not at runtime (for some stupid ass reason)-->
        <item name="actionMenuTextAppearance">@style/ActionMenuTheme</item>
        <!--For some stupid ass reason, this changes the menu items ONLY if they're in the toolbar-->
        <item name="actionMenuTextColor">@android:color/holo_green_light</item>
        <!--For some stupid ass reason, this is the only way to change the menu items textappearance-->
        <item name="android:itemTextAppearance">@style/ActionMenuTheme</item>
        <!--For some stupid ass reason, this is the only way to change the menu icon colors...-->
        <item name="android:colorControlNormal">@android:color/holo_red_dark</item>
    </style>

    <style name="SideToolbarTitleTextAppearance">
        <item name="android:textColor">@android:color/white</item>
        <item name="android:textSize">25sp</item>
        <item name="android:typeface">serif</item>
    </style>

    <style name="SideToolbarSubTitleTextAppearance">
        <item name="android:textColor">@android:color/holo_purple</item>
        <item name="android:textSize">10sp</item>
        <item name="android:typeface">monospace</item>
    </style>

    <style name="ActionMenuItemTextAppearance">
        <item name="android:textColor">@android:color/holo_green_light</item>
        <item name="android:textSize">10sp</item>
        <item name="android:typeface">monospace</item>
    </style>

    <style name="ActionMenuTheme">
        <item name="android:textColor">@android:color/holo_green_light</item>
        <item name="android:typeface">monospace</item>
        <item name="android:textSize">5sp</item>
        <item name="android:textAllCaps">false</item>
    </style>
```
### Side Navigation Activity
Your Activity:
```
class SideNavActivity : NavViewActivity() {
    override val navViewDelegate = JetpackSideNavDelegate(this, R.menu.side_nav_menu, R.navigation.side_nav_graph)
}

```
Your Navigation Graph:
```
<?xml version="1.0" encoding="utf-8"?>
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
            xmlns:app="http://schemas.android.com/apk/res-auto"
            android:id="@+id/main_nav_graph"
            app:startDestination="@id/firstRootFragment">


    <fragment android:id="@+id/firstRootFragment" android:name="com.hutchins.navuitest.side.FirstRootFragment"
              android:label="FirstRootFragment">
        <action android:id="@+id/action_firstRootFragment_to_firstAFragment" app:destination="@id/firstAFragment"/>
    </fragment>
    <fragment android:id="@+id/firstAFragment" android:name="com.hutchins.navuitest.side.FirstAFragment"
              android:label="FirstAFragment">
    </fragment>
    
</navigation>
```
`label` on the Navigation Graph will be the Title Bar text of the Fragment when it is navigated to (If the Toolbar is configured to show, that is!). 

You menu resource xml file: 
```
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <item
        android:id="@+id/firstRootFragment"
        android:title="First Root"/>
</menu>
```

Your FirstRootFragment:
```
class FirstRootFragment : JetpackScreenFragment() {
    override fun onStartPrimaryNavFragment(destination: NavDestination) {
        super.onStartPrimaryNavFragment(destination)
        // Called when this Fragment is the current Screen.
    }

    override fun onStopPrimaryNavFragment() {
        super.onStopPrimaryNavFragment()
        // Called when this Fragment is no longer the current Screen
    }

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        // TODO Inflate your view and return it. 
    }
}
```

This gives you a kickstarted Activity with a Side Navigation Drawer. There will only be one item in the side navigation drawer, but you can add more by adding `JetpackScreenFragment`s to the Navigation Graph and adding their IDs to the menu resource file. 