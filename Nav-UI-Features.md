# Features of NavUI
## Screen Fragment Toolbar Customization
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

## Navigation View Customization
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
