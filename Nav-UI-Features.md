# Features of NavUI


## Screen Fragment Toolbar Behavior
The following calls are a subset of the Toolbar customization options available to a JetpackScreenFragment. 
### At runtime:
```
class MyScreenFragment : JetpackScreenFragment() {
    
    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        ...
        // This will change the "Up" behavior for this screen. For Side Navigation Views, this would mean changing the Hamburger Icon
        // into a back button (or vice versa). On Bottom Navigation Views, this will hide or show the Up button. 
        // Default behavior of the Up Button follows the Android Navigation Architecture component. 
        jetpackNavUIController.setToolbarOverrideUp(true)

        jetpackNavUIController.setToolbarTitle("Hello World")

        jetpackNavUIController.setToolbarSubtitle("I am a subtitle")

        jetpackNavUIController.setToolbarVisibility(JetpackToolbarDelegate.ToolbarVisibilityState.GONE)

        jetpackNavUIController.setToolbarVisibility(JetpackToolbarDelegate.ToolbarVisibilityState.INVISIBLE)

        jetpackNavUIController.setToolbarVisibility(JetpackToolbarDelegate.ToolbarVisibilityState.VISIBLE)

        ...
        return view
    }
}
```
### Or in the Navigation Graph:
```
    <fragment android:id="@+id/myScreenFragment" android:name="com.example.example.MyScreenFragment"
              android:label="My Title of Screen Fragment">
 
        <argument
            android:name="@string/navigation_override_up"
            app:argType="boolean"
            android:defaultValue="true"/>

        <argument
            android:name="@string/navigation_toolbar_visibility"
            app:argType="reference"
            android:defaultValue="@integer/navigation_toolbar_visibility_gone"/>

        <argument
            android:name="@string/navigation_toolbar_visibility"
            app:argType="reference"
            android:defaultValue="@integer/navigation_toolbar_visibility_invisible"/>

        <argument
            android:name="@string/navigation_toolbar_visibility"
            app:argType="reference"
            android:defaultValue="@integer/navigation_toolbar_visibility_visible"/>

        <argument
            android:name="@string/navigation_toolbar_subtitle"
            app:argType="string"
            android:defaultValue="My subtitle"/>
    </fragment>
```



## Navigation View Behavior
Another subset of features
### At runtime:
```
class MyScreenFragment : JetpackScreenFragment() {
    
    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        ...
        // This changes if the Navigation View is visible/Accessible. For side navigation activities, this locks the drawer inaccessible
        // To the user. For Bottom Navigation views, this makes it disappear for this screen. 
        jetpackNavUIController.setNavViewVisibility(true)
        ...
        return view
    }
}
```
### Or in the navigation graph:
```
    <fragment android:id="@+id/myScreenFragment" android:name="com.example.example.MyScreenFragment"
              android:label="My Title of Screen Fragment">
 
        <argument
            android:name="@string/navigation_view_gone"
            app:argType="boolean"
            android:defaultValue="true"/>
    </fragment>
```



## Toolbar animations!
```
class MyScreenFragment : JetpackScreenFragment() {
    
    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        ...
        // Animate the Toolbar GONE over 1 second, regardless of current Toolbar visibility state:
        jetpackNavUIController.animateToolbarVisibility(JetpackToolbarDelegate.ToolbarVisibilityState.GONE, 1000L)
        ...
        return view
    }
}
```



## Lifecycle Safety
Any changes made at runtime will persist for the lifetime of that ScreenFragment in the Navigation Graph. This includes orientation changes. The lifecycle of a Screen Fragment on the Navigation Graph is equivalent to the lifetime that ScreenFragment is on the backstack **or** the currently visible ScreenFragment. This allows you to not have to worry about some statefulness of the screens when you want your screens to have some dynamic behavior. 

If your screen sets the Toolbar GONE, and then the user navigates forward to a new screen, when returning back, the Toolbar will still be GONE. 

Does your app like to re-use fragments at different places in the Navigation Graph, but you want different Toolbar/NavigationView experiences? Solved! Simply set the Toolbar/Navigation View configurations in the navigation graph itself, and this library will do the hard work for you. Each Fragment is an individual instance, so it can have individual configurations of Toolbar/NavigationView customizability.



## Action Menu Configurability
Like everything else, action menus can be set explicitly to each screen. They are also persisted for lifecycle orientation changes or navigations. 
### At runtime:
```
class MyScreenFragment : JetpackScreenFragment() {
    
    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        ...
        jetpackNavUIController.setToolbarActionMenu(R.menu.first_a_action_menu)
        ...
        return view
    }

    override fun onActionItemSelected(item: MenuItem): Boolean {
        when(item.itemId){
            R.id.clickme -> {
                jetpackNavUIController.setToolbarSubtitle("Look at this cool subtitle!")
                return true
            }
        }
        return super.onActionItemSelected(item)
    }
}
```

### Or in the Navigation Graph:
```
    <fragment android:id="@+id/myScreenFragment" android:name="com.example.example.MyScreenFragment"
              android:label="My Title of Screen Fragment">
 
        <argument
            android:name="@string/navigation_toolbar_action_menu"
            app:argType="reference"
            android:defaultValue="@menu/action_menu_id"/>
    </fragment>
```



## No exceptions or customization race conditions when customizing!
You won't have any bugs where two or more Fragments change the Toolbar or Navigation View at the same time. All changes are carefully synchronized on the lifecycle of navigation. 

You also don't have to worry about calling the customizations at the wrong time in the lifecycle. If the calls are made at the wrong time, they are queued up behind-the-scenes and ran when the ScreenFragment becomes the active screen. If an asynchronous task is running when you navigate away, and it makes a modification to the toolbar, you'll see the modification when you come back to the screen. For free!



## Back button and/or UpButton overrides per Screen
```
class MyScreenFragment : JetpackScreenFragment() {
    
    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        ...
        upButtonOverrideProvider.setUpButtonOverride(object : NavigationOverrideClickListener {
            override fun onClick(): Boolean {
                // Do stuff, and return true if you handled this up request, or false if you want normal navigation to take place.
                return true
            }
        })
        backButtonOverrideProvider.setBackButtonOverride(object : NavigationOverrideClickListener {
            override fun onClick(): Boolean {
                // Do stuff, and return true if you handled this up request, or false if you want normal navigation to take place.
                return true
            }
        })
        ...
        return view
    }

}
```



## UI Styling and Customization
### At runtime:
These are a subset of customizable options at runtime. This mostly shows how to gain safe references to the Toolbar or Navigation View.
```
class SideNavActivity : NavViewActivity() {
    override val navViewDelegate = JetpackSideNavDelegate(this, R.menu.side_nav_menu, R.navigation.side_nav_graph)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val toolbar = navViewDelegate.toolbar
        toolbar.setTitleTextAppearance(this, R.style.SideToolbarTitleTextAppearance)
        toolbar.setSubtitleTextAppearance(this, R.style.SideToolbarSubTitleTextAppearance)
        toolbar.setBackgroundColor(ContextCompat.getColor(this, android.R.color.holo_blue_dark))
        navViewDelegate.upDrawable.color = ContextCompat.getColor(this, android.R.color.holo_blue_light)
    }
}
```

### Or Design your own xml Activity Layout
You can create your own layout file for the activity layout if desired. The Nav UI library needs to know the ids of various layout elements, which you can find inside the JetpackSideNavDelegate, JetpackNoNavDelegate, and JetpackBottomNavDelegate. Each Delegate requires there be a FrameLayout with the id `navHost` in the activity layout resource, as this will be where the NavHostFragment will be placed. 

I recommend starting with copying the source layout files for your desired Navigation View. 

[The source files for Navigation Activities](https://github.com/taekwonjoe01/BetterJetpackNav/tree/master/navui/src/main/res/layout)

After creating your own layout resource file for the activity, you must sub-class the appropriate Jetpack Navigation Delegate and override the variables that point to the new resource file:
```
class CustomLayoutBottomNavigationDelegate(navViewActivity: NavViewActivity, navigationMenuResId: Int, navGraphResId: Int): JetpackBottomNavDelegate(navViewActivity, navigationMenuResId, navGraphResId) {

    override val activityLayoutResId: Int = R.layout.activity_main
    
    // The following are needed if you changed the resource Ids from the defaults:
//    override val constraintLayoutResId: Int = R.id.constraintLayout

//    override val appBarLayoutResId: Int = R.id.toolbarLayoutId

//    override val toolbarResId: Int = R.id.toolbarId

//    override val bottomNavResId: Int = R.id.bottonNavigationViewId
    
}

class BottomNavActivity : NavViewActivity() {
    override val navViewDelegate = CustomLayoutBottomNavigationDelegate(this, R.menu.side_nav_menu, R.navigation.side_nav_graph)
}
```
