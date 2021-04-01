# NavCore Wiki
So you're using the Navigation Architecture Component, and you want a nice, safe way for your Fragments to understand where they are in the lifecycle of Navigation? This is the library for you! 

Here I create a state-machine that listens to the navigation engine and lets your Fragments and Activities know when a new Fragment is navigated to (or back to) and when it is considered the single "live" fragment. 

## Latest Release Notes
## Getting Started
All your Fragments that are in the navigation_graph.xml file that are children of `PrimaryNavFragment` will receive the following lifecycle overrides for convenience.

You can declare alternate Fragments that do not inherit PrimaryNavFragment in your navigation graph, and these will be ignored by the Navigation lifecycle engine. This allows for flexibility with Fragments declared that are dialogs, or Fragments inside of Fragments.
```
class SomeFragament : PrimaryNavFragment() {

    open fun onStartPrimaryNavFragment(destination: NavDestination) {
        // Between here and onNotCurrentNavFragment, this Fragment is active in the NavController.
    }

    open fun onStopPrimaryNavFragment() {
        // This Fragment was navigated away from, but might still be on the backstack.
    }
}
```
You Activity can get references to these Fragments safely via its own overridable method.
```
class MainActivity : NavigationActivity() {
    override val navigationGraphResourceId = R.navigation.main_nav_graph
    override val navigationHostResourceId = R.id.navHost

    override fun onSetContentView() {
        setContentView(R.layout.activity_main)
    }

    override fun afterPrimaryNavigation(primaryNavFragment: PrimaryNavFragment) {
        // The activity now has a reference to the PrimaryNavFragment that is currently active in the navigation.
    }
}
```