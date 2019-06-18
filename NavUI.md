# NavUI Wiki
The Navigation Architecture component sample apps provide decent examples of how to build and launch your first Single-Activity Multi-Fragment Android app, but there are a lot of basic, fundamental missing features that any app will want. 

Generally, a Single-Activity Multi-Fragment architecture consists of the Activity inflating a view with a Toolbar and NavigationView (Side or Bottom). Then, each "screen" exists as a Fragment that will be managed by a Fragment manager. 

This architecture is missing a crucial feature that any app will need - a way for these Fragments (or Screens) to configure the Toolbar/Navigation View which they are the current navigation!

Maybe, your Fragment wants to make runtime changes to the Toolbar, like set the title, subtitle, Icons, action menu, or its visibility state? That's harder than it should be to do in this architecture, and usually the state is not persisted from Fragment to Fragment. 

This library does this for you! You can choose your Activity Navigation Style (Side Drawer Navigation, Bottom Navigation, or No Navigation View at all). You can style these layouts any way you like and then proceed to make your "screens" (or Fragments). Each Fragment has it's own "Config" that is read by the Activity when navigation occurs, and the Activity's layout is configured according to that. These configurations are persisted through screen rotations and forward/backways navigations! Make runtime changes, and they also persist!

## Latest Release Notes
## Getting Started
TODO

## Usage
TODO

## Older Release Notes