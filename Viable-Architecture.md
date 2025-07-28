Viable is currently being developed using Godot and GDScript. Being familiar with Godot will greatly help with understanding this section!

## Components
We have decided to go with a composition over inheritance approach when it comes to developing in Godot. This allows for more re-usability and modular code, and we dub them as Components.

For example, if an object needs to be draggable, we simply attach a `DragComponent` node. Or, if an object is a container and can hold substances, we attach a `ContainerComponent` node. 

In Godot, you can register a new type by giving a script a `class_name` which can then act as custom nodes. It can also be useful for finding nodes by type quickly. Most of the Components mentioned below have a `class_name` and is what allows them to be added as a node in the scene tree.

This approach makes it very easy to reuse code and add/remove certain functionality.

Here is a list of Components that are being used and a brief description as to what they do:
- `SelectableCanvasGroup`: Provides functionality for determining whether any child sprites are being hovered by the mouse and allows them to be outlined. *Does not do anything by itself*.
- `SelectableComponent`: Highlights a specified `SelectableCanvasGroup` when it's being hovered and allows it to be clicked. Only the topmost visible one will be highlighted and clickable.
- `DragComponent`: Derives from `SelectableComponent`. Allows an object to be dragged and dropped.
- `InteractionArea`: A custom type `Area2d` that is used to detect if other objects are overlapping the object
- `InteractionComponent`: Used in conjunction with `InteractionArea` and automatically connects the area to the `InteractionHandler` singleton.
- `ContainerComponent`: Maintains a list of stored substances. Allows mixing and heating, and provides functionality for adding and taking substances from the container.

## Singletons
Singletons are scripts that can be accessed anywhere within other scripts. They are essentially Globals and are useful to manage certain states or data of the game.

List of Singletons we use:
- `GameSettings`: Handles states depending on the user's settings like how long a pop-up should exist for.
- `GameState`: Keeps track of certain states like if something is currently being dragged or what objects are currently interacting with each other.
- `Selectables`: Manages `SelectableComponents`, ensuring that only the topmost one is clickable.
- `InteractionHandler`: Updates `GameState` interaction variables and is responsible for initiating an interaction between objects.

## Camera System
In some cases, the camera needs to zoom in and change position. This is handled using the `TransitionCamera` camera node. This camera should always be the active camera. The camera system utilizes other `Camera2d` nodes for the `TransitionCamera` to base its zoom and position properties off of. This is done by setting the `GameState.target_camera` to a specific `Camera2d`. For example, the Microwave has a camera node attached to it to represent what it looks like when zoomed in. When the `GameState.target_camera` is set to this camera, the `TransitionCamera` will know the zoom value and position, and transition to a zoomed in view of the Microwave.


