# Welcome to the BetterJetpackNav wiki!
BetterJetpackNav is two small libraries I built intended to simplify Android lifecycles with respect to Activity, Fragment, and Navigation Architecture Component. 

The first library, navcore, creates a new lifecycle, one this is a synchronization between the Activity, Fragment, and Navigation component lifecycles. 

The second library, navui, is built on the first, and provides a much better and complete Jetpack structure for a single-activity multiple-fragment Android architecture. It defines a single activity that has a layout with a Toolbar and some sort of "Navigation View", and then provides a synchronized, state-persistent API for Fragments to interact with that UI in safe, legal ways. Provided with this library is a few ready-to-go Activities and Fragments that are ready to use in your libraries today! But if it doesn't meet your needs, the library provides a "build your own" abstraction. 

## Setup
Both libraries are AndroidX libraries, and any project wishing to use them must first migrate to AndroidX.

### NavCore

```

allprojects {
    repositories {
        google()
        jcenter()
        maven { url 'https://jitpack.io' } // Add this line in your PROJECT level build.gradle
    }
}

```

`implementation 'com.github.taekwonjoe01.BetterJetpackNav:navcore:1.0.0-rc1'`

### NavUI

```

allprojects {
    repositories {
        google()
        jcenter()
        maven { url 'https://jitpack.io' } // Add this line in your PROJECT level build.gradle
    }
}

```

```
    implementation 'com.github.taekwonjoe01.BetterJetpackNav:navcore:1.0.0-rc1'
    implementation 'com.github.taekwonjoe01.BetterJetpackNav:navui:1.0.0-rc1'
```

## [NavCore](https://github.com/taekwonjoe01/toolbox/wiki/NavCore)
So you're using the Navigation Architecture Component, and you want a nice, safe way for your Fragments to understand where they are in the lifecycle of Navigation? This is the library for you! 

Here I create a state-machine that listens to the navigation engine and lets your Fragments and Activities know when a new Fragment is navigated to (or back to) and when it is considered the single "live" fragment. 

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
[Checkout the wiki!](https://github.com/taekwonjoe01/toolbox/wiki/NavCore)

## [NavUI](https://github.com/taekwonjoe01/toolbox/wiki/NavUI)
The Navigation Architecture component sample apps provide decent examples of how to build and launch your first Single-Activity Multi-Fragment Android app, but there are a lot of basic, fundamental missing features that any app will want. 

Generally, a Single-Activity Multi-Fragment architecture consists of the Activity inflating a view with a Toolbar and NavigationView (Side or Bottom). Then, each "screen" exists as a Fragment that will be managed by a Fragment manager. 

This architecture is missing a crucial feature that any app will need - a way for these Fragments (or Screens) to configure the Toolbar/Navigation View which they are the current navigation!

Maybe, your Fragment wants to make runtime changes to the Toolbar, like set the title, subtitle, Icons, action menu, or its visibility state? That's harder than it should be to do in this architecture, and usually the state is not persisted from Fragment to Fragment. 

This library does this for you! You can choose your Activity Navigation Style (Side Drawer Navigation, Bottom Navigation, or No Navigation View at all). You can style these layouts any way you like and then proceed to make your "screens" (or Fragments). Each Fragment has it's own "Config" that is read by the Activity when navigation occurs, and the Activity's layout is configured according to that. These configurations are persisted through screen rotations and forward/backways navigations! Make runtime changes, and they also persist!

[Checkout the wiki!](https://github.com/taekwonjoe01/toolbox/wiki/NavUI)
