## Mobile-First Design and Implementation

The engine will be designed using the **'mobile-first'** paradigm. Although most of the design/layout for a specific game is in the hands of the implementer, the engine will still assume that the implementer is using a mobile-first approach. This is because it is assumed that a mobile-first implementation will require more support than a desktop-first implementation (i.e. a desktop-first approach is unlikely to be hindered by a mobile-first engine).

The aim is to provide a responsive style of implementation; however, instead of detecting a user's screen size initially, instead the user will be directed to choose a screen type upon entering a game: mobile, tablet, or desktop. This is intended to give users a choice of screen types regardless of which device they are actually using to play the game. After the user has chosen a screen type, this choice will be used to influence the game layout and UI in a traditionally responsive manner.

### Example

A user is on a desktop computer, about to play a game. Upon entering an initialised game, they are offered a choice of 'desktop', 'tablet', or 'mobile' screen types. They choose 'mobile' screen type. The game screen offers them the same layout and interactivity as a mobile user, but allowing for mouse input instead of touch input. If the user chooses to resize their game window, the CSS will behave responsively and the layout may be adjusted, but ultimately the mobile implementation will be maintained, without switching to a tablet or desktop implementation.

## Player input and card movement

Drag-and-drop behaviour for card games has been considered typical since Windows '95, but depending on the type of game and number of cards, this could be a non-ideal game mechanic for users on small screens. To accommodate this consideration, engine behaviour will start with mobile-first alternatives to drag-and-drop card manipulation, and later implement drag-and-drop features as a user-configurable enhancement to gameplay.

In line with mobile-first design and implementation, the game engine will be built to work without the use of any hover states, and will allow for touch inputs as well as clicks. The use of hover states (eg. for tooltips) will also be implemented as a user-configurable enhancement.
