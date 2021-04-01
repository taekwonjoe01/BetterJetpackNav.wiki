# Welcome to the BetterJetpackNav wiki!
BetterJetpackNav is two small libraries I built intended to simplify Android lifecycles with respect to Activity, Fragment, and Navigation Architecture Component. 

The first library, [NavCore](https://github.com/taekwonjoe01/toolbox/wiki/NavCore), creates a new lifecycle, one this is a synchronization between the Activity, Fragment, and Navigation component lifecycles. 

The second library, [NavUI](https://github.com/taekwonjoe01/toolbox/wiki/NavUI), is built on the first, and provides a much better and complete Jetpack structure for a single-activity multiple-fragment Android architecture. It defines a single activity that has a layout with a Toolbar and some sort of "Navigation View", and then provides a synchronized, state-persistent API for Fragments to interact with that UI in safe, legal ways. Provided with this library is a few ready-to-go Activities and Fragments that are ready to use in your libraries today! But if it doesn't meet your needs, the library provides a "build your own" abstraction. 

## Update Notes
### 3.0.0
-Updated dependencies to support navigation architecture component up to versions 2.3.4.
-Added unit tests.
-Fixed bugs.
-Refactored public API related to Navigation Delegate flexibility. This allows for clients to have more control over defining and styling Activity layout files, but still allowing the features of the Navigation UI to work. 

### 2.0.0
-Updated gradle
-navCore and navUI minSdk set to 14, compile versino to 29
-Updated to navigation architecture component versino 2.1.0
#### navCore
-Deprecated onNavigated in favor of new API's:
-Added open fun `onBeforeSynchronizedNavigated` and `onAfterSynchronizedNavigated` to NavigationActivity. 
-Updated to latest Navigation Architecture Component library version which solved a few navigation bugs. Removed the code that was compensating for these bugs.
#### navUI
-Updated to latest navCore code.
-jetpackNavUIController methods now allow null in some cases. This will allow a client to "reset to the arguments provided by the nav-graph". 
-Added two new open functions to `JetpackScreenFragment`: `onActionItemSelected` and `onActionMenuCreated`. This is an improvement to how the action menu was handled previously. Bear in mind any existing fragments relying on `onOptionsMenuItemSelected` callback will need to be updated to `onActionItemSelected`. This also allows for easier references to the action menu to change visibility or other details at runtime. Client should be aware this reference should be maintained in a Weak manner. 
-Fixed a bug where setting the Toolbar to Gone left a thin strip of pixels at the top where you could still see the toolbar. 
-Fixed a bug where animating the toolbar state brought the navigation view state back into view (bottom navigation specifically). 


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

`implementation 'com.github.taekwonjoe01.BetterJetpackNav:navcore:3.0.0-rc02'`

[Checkout the NavCore wiki!](https://github.com/taekwonjoe01/toolbox/wiki/NavCore)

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
    implementation 'com.github.taekwonjoe01.BetterJetpackNav:navcore:3.0.0-rc02'
    implementation 'com.github.taekwonjoe01.BetterJetpackNav:navui:3.0.0-rc02'
```

[Checkout the NavUI wiki!](https://github.com/taekwonjoe01/toolbox/wiki/NavUI)


