Viable is currently being developed using Godot and GDScript. Being familiar with Godot will greatly help with understanding this section!

## Components
We have decided to go with a composition over inheritance approach when it comes to developing in Godot. This allows for more re-usability and modular code, and we dub them as Components.

For example, if an object needs to be draggable, we simply attach a `DragComponent` node. Or, if an object is a container and can hold substances, we attach a `ContainerComponent` node. 

In Godot, you can register a new type by giving a script a `class_name` which can then act as custom nodes. It can also be useful for finding nodes by type quickly. Most of the Components mentioned below have a `class_name` and is what allows them to be added as a node in the scene tree.

This approach makes it very easy to reuse code and add/remove certain functionality.

Here is a list of Components that are being used and a brief description as to what they do:
- `SelectableCanvasGroup`: Provides functionality for determining whether any child sprites are being hovered by the mouse and allows them to be outlined. *Does not do anything by itself*.
- `DragComponent`: Derives from `SelectableComponent`. Allows an object to be dragged and dropped.
- `InteractableArea`: A custom type `Area2d` that is used to detect if other objects are overlapping the object and automatically connects the body to the `Interaction` singleton. The script attached to this is where interaction logic should be handled.
- `ContainerComponent`: Maintains a list of stored substances. Allows mixing and heating, and provides functionality for adding and taking substances from the container.

## Node conventions
Many object-oriented languages have some concept of an "interface", i.e., a type-safe way of expressing that an object implements a particular set of behaviors. Godot does not have interfaces, so we instead achieve this through particular arrangements of nodes.

One of the most important node types is `DragComponent`, which allows an object to be picked up and put down by the user and plays an important role in interaction handling. It has two exported variables that need to be set to other nodes in order to function:
- `body` (of type `LabBody`) is the object that will follow the mouse when the `DragComponent` is active.
- `interact_canvas_group` (of type `SelectableCanvasGroup`) is a `CanvasGroup` whose children will be outlined when hovered with the mouse, and that can be clicked to activate the `DragComponent`. Generally, these nodes will be arranged like this:

```
○ LabBody
│
├─○ SelectableCanvasGroup
│ │
│ ├─○ Sprite2D
│ │
│ └─○ Sprite2D2
│
└─○ DragComponent (body: $%LabBody, interact_canvas_group: $%SelectableCanvasGroup)
```

Despite the fact that the `DragComponent` is the primary driver of the drag behavior, it is the `LabBody` that is considered the "root" of the object. By convention, any nodes that provide extra behavior to a `LabBody` should be made direct children of it. For example, the `DragComponent` here is the direct child of the `LabBody` it controls. Note that since the `DragComponent` has the nodes it depends on injected into exported variables, it will still work even when not made a direct child of the object. However, other systems *require* that certain nodes be made children of a `LabBody` in order to work.

A `ContainerComponent` is a node type that keeps track of a set of stored substances and their amounts. Any `LabBody` with a `ContainerComponent` as a direct child is considered to be a container whose contents are stored in that `ContainerComponent`. For example, let's say you are writing code for a microwave and have access to a `LabBody` `b` that has been placed into the microwave. Then you might write code like this to heat up the container:
```gdscript
# Gen an array of children of `b` of type `ContainerComponent`.
var containers := b.find_children("", "ContainerComponent", false)

if containers:
    # The object has a container component as a child, so we can heat it up through that.
    containers[0].temperature += 10
```

## Singletons
Singletons are scripts that can be accessed anywhere within other scripts. They are essentially Globals and are useful to manage certain states or data of the game.

List of Singletons we use:
- `GameSettings`: Handles states depending on the user's settings like how long a pop-up should exist for.
- `Interaction`: Handles what to do when the user's mouse is hovered over an interactable object, user input when clicking on an interactable, and also object to object interactions.

## Camera System
In some cases, the camera needs to zoom in and change position. This is handled using the `TransitionCamera` camera node. This camera should always be the active camera. The camera system utilizes other `Camera2d` nodes for the `TransitionCamera` to base its zoom and position properties off of. This is done by setting the `GameState.target_camera` to a specific `Camera2d`. For example, the Microwave has a camera node attached to it to represent what it looks like when zoomed in. When the `GameState.target_camera` is set to this camera, the `TransitionCamera` will know the zoom value and position, and transition to a zoomed in view of the Microwave.

## Scoopula System
When dragged over other objects, the scoopula detects if the object is a `RigidBody2D` and has a `ContainerComponent` as one of its children. (Only objects that can hold substances will have this component.) If this condition is satisfied, a `ContainerComponent` will be added to the scoopula, allowing for a substance to be scooped from another container. Users can determine how many milliliters of a substance they can pick up via the associated slider before pressing the scoop button. The container's substance volume is reduced while the scooped substance is added to the scoopula's `substance` array. When dispensing a substance from the scoopula, as long as the target container is not full, the volume of the substance within the container increases while the `substances` array is cleared. This signifies the scoopula being completely emptied.

## Scale System
When other objects are dragged on top of it, the scale detects if the object is a `RigidBody2D` and has a `ContainerComponent` as one of its children. If this condition is satisfied, a panel will appear displaying the current weight of the container and all of its contents in milligrams. Pressing the tare button will set the weight to be displayed on the scale as 0. Any substances added to a container while the it rests on top of the scale will be taken into account when displaying the weight. 
