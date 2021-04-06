# Mobile Mode Plugin

The MobileMode plugin try to make it easier to use Liferea on a mobile phone:

## Features:
  * The Liferea is set to a psuedo-single view mode. Only one of the 3 views (feedlist/itemlist/item) are shown at a time.

  * Using **swipe action** from **the BOTTOM of the window** to switch among the 3 views:
     | Swipe Direction      | View
     |----------------------|------------
     | :arrow_right: Right  | Previous View
     | :arrow_left: Left    | Next View

    **Tips**: To avoid confusing the app from other drag&drop events, the swipe action should start from the `StatusBar` at the bottom of the screen.

  * Using **swipe up** action from **the BOTTOM of the window** to do some actions:
     | View      |Swipe Direction                  | Action
     |-----------|---------------------------------|-----------------
     | Item View | :arrow_up: Up                   | Next Unread Item
     | Item View | :arrow_upper_left: Upper Left   | Previous Item
     | Item View | :arrow_upper_right: Upper Right | Next Item

  * Move the `MenuBar` to the `StatusBar` as a dropdown menu.

  * The `unread` label at the end of the `StatusBar` can be clicked to goto next unread item. This feature is builtin to the Liferea.

## Actions
There are a few actions introduced by the Mobile Mode plugin. The actions can be bind to shortcut keys for easy access.

|Action                        | Description 
|------------------------------|-------------
|mobile-mode-show-feed-list    | Show the FeedList
|mobile-mode-show-item-list    | Show the ItemList
|mobile-mode-show-item         | Show the Item View
|mobile-mode-show-left         | Show the view left to the current view
|mobile-mode-show-right        | Show the view right to the current view

