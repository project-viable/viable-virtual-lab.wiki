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

## Scoopula System
When dragged over other objects, the scoopula detects if the object is a `RigidBody2D` and has a `ContainerComponent` as one of its children. (Only objects that can hold substances will have this component.) If this condition is satisfied, a `ContainerComponent` will be added to the scoopula, allowing for a substance to be scooped from another container. Users can determine how many milliliters of a substance they can pick up via the associated slider before pressing the scoop button. The container's substance volume is reduced while the scooped substance is added to the scoopula's `substance` array. When dispensing a substance from the scoopula, as long as the target container is not full, the volume of the substance within the container increases while the `substances` array is cleared. This signifies the scoopula being completely emptied.

## Scale System
When other objects are dragged on top of it, the scale detects if the object is a `RigidBody2D` and has a `ContainerComponent` as one of its children. If this condition is satisfied, a panel will appear displaying the current weight of the container and all of its contents in milligrams. Pressing the tare button will set the weight to be displayed on the scale as 0. Any substances added to a container while the it rests on top of the scale will be taken into account when displaying the weight. 
