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
        // Called when this Fragment is no longer the current Screen
    }

    override fun onStopPrimaryNavFragment() {
        super.onStopPrimaryNavFragment()
        // Called when this Fragment is the current Screen.
    }

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        // TODO Inflate your view and return it. 
    }
}
```

This gives you a kickstarted Activity with a Side Navigation Drawer. There will only be one item in the side navigation drawer, but you can add more by adding `JetpackScreenFragment`s to the Navigation Graph and adding their IDs to the menu resource file. 