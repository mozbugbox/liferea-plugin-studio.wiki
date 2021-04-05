# Mobile Mode Plugin

The MobileMode plugin try to make it easier to use Liferea on a mobile phone:

## Features:
  * The Liferea is set to a psuedo-single view mode. Only one of the 3 views (feedlist/itemlist/item) are shown at a time.

  * Using **swipe action** from **the BOTTOM of the window** to switch among the 3 views:
     | Swipe Direction      | View
     |----------------------|------------
     | :arrow_right: Right  | Previous View
     | :arrow_left: Left    | Next View

    **Tips**: To avoid confusing the app from other drag&drop events, the swipe action should start from the `status bar` at the bottom of the screen.

  * Using **swipe up** action from **the BOTTOM of the window** to do some actions:
     | View      |Swipe Direction                  | Action
     |-----------|---------------------------------|-----------------
     | Item View | :arrow_up: Up                   | Next Unread Item
     | Item View | :arrow_upper_left: Upper Left   | Previous Item
     | Item View | :arrow_upper_right: Upper Right | Next Item
