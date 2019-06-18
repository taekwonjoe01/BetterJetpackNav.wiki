# NavCore Wiki
So you're using the Navigation Architecture Component, and you want a nice, safe way for your Fragments to understand where they are in the lifecycle of Navigation? This is the library for you! 

Here I create a state-machine that listens to the navigation engine and lets your Fragments and Activities know when a new Fragment is navigated to (or back to) and when it is considered the single "live" fragment. 

## Latest Release Notes
## Getting Started
All your Fragments that are in the navigation_graph.xml file must be children on `BaseNavFragment`. Your `BaseNavFragment` children now have overridable methods `onCurrentNavFragment` and `onNotCurrentNavFragment` that defile the lifecycle similarly to all other lifecycle callbacks.
```
class SomeFragament : BaseNavFragment() {

    override fun onCurrentNavFragment(destination: NavDestination) {
        // Between here and onNotCurrentNavFragment, this Fragment is active in the NavController.
    }

    override fun onNotCurrentNavFragment() {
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

    override fun onNavigated(baseNavFragment: BaseNavFragment) {
        // The activity now has a reference to the Fragment that is currently active in the navigation.
    }
}
```

## Usage
TODO

## Older Release Notes