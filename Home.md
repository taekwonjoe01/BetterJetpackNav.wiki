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

[Checkout the wiki!](https://github.com/taekwonjoe01/toolbox/wiki/NavCore)

## [NavUI](https://github.com/taekwonjoe01/toolbox/wiki/NavUI)


[Checkout the wiki!](https://github.com/taekwonjoe01/toolbox/wiki/NavUI)
