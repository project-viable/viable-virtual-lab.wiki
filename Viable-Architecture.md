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
# Get an array of children of `b` of type `ContainerComponent`.
var containers := b.find_children("", "ContainerComponent", false)

if containers:
    # The object has a container component as a child, so we can heat it up through that.
    containers[0].temperature += 10
```

## Group namespaces
As an example, let's consider the attachment feature, which uses [groups](https://docs.godotengine.org/en/4.4/tutorials/scripting/groups.html) to mark which objects can be attached to which attachment areas. E.g., the pipette stand is set to only accept objects in the `attachment:pipette` group. The pipette is then added to that group to allow it to be attached to the pipette stand.

Since any object can have its own custom attachment points, the amount of total possible attachment points is theoretically infinite. So to avoid collisions with other groups not related to attachments, we prefix all attachment groups with `attachment:`. You can think of `attachment` as being a sort of namespace for groups.

By convention, any feature `<feature>` that has multiple groups associated with it should namespace its groups by giving them names in the form `<feature>:<group>`. The namespace should also be added to the [groups](#Groups) section of this wiki.

## Groups
- `attachment:*`: specifies whether an object can be attached to an `AttachmentInteractableArea`. This group might be either whitelisted or blacklisted for any given `AttachmentInteractableArea`.
- `emptyable`: a container that can be emptied into the biohazard bin.

## Singletons
[Singletons](https://docs.godotengine.org/en/4.4/tutorials/scripting/singletons_autoload.html) are scripts that can be accessed anywhere within other scripts. They are essentially Globals and are useful to manage certain states or data of the game.

List of Singletons we use:
- `GameSettings`: Handles states depending on the user's settings like how long a pop-up should exist for.
- `Interaction`: Handles what to do when the user's mouse is hovered over an interactable object, user input when clicking on an interactable, and also object to object interactions.

## Interaction
The interaction system aims to solve three main problems:
1. When the user makes an input (by pressing a mouse button or keyboard key or something), it should only do *one* thing. E.g., if they are holding a graduated cylinder over multiple flasks and attempt to pour, then the graduated cylinder should only pour into one of the other containers.
2. There should be some way of meaningfully prioritizing some interactions over others. For example, when picking up an object, the topmost one should almost always be prioritized over objects under it.
3. It should be possible to know what interaction is going to take place before it happens, so that it can be displayed to the user in the form of button prompts or outlined sprites or whatever. It should also be flexible enough to support multiple different indication methods.

Godot already has a built-in way of solving problem 1. By catching input in the `_unhandled_input` function and calling `Viewport.set_input_as_handled`, the input event will not propagate any further and will only be used by the current node. However, this fails to solve problem 2, since the only deciding factor in what node receives the input is the tree order of the nodes. It also doesn't solve problem 3, since the input handling node is not decided until the input is actually made.

Our solution is to introduce a singleton, `Interaction`, that acts as a mediator for all interactions and provides access to the current state of the interaction system. There are also three different types of nodes (which I will refer to as "interaction nodes") that are managed by `Interaction` and can be extended to add interaction functionality to something:
- An `InteractableComponent` can be interacted with only when the user is not currently dragging an object. This includes `DragComponent`s themselves, which are clickable when the mouse is hovering over them. These should also be used for anything that behaves like a button or lever or something. As a special case, the currently active `DragComponent` is allowed to interact, to allow the user to click to set it down.
- An `InteractableArea` is an `Area2D` that can only be interacted with if the user is dragging an object and that object is currently overlapping the area. For example, the microwave has one of these, which allows the user to place objects into it.
- A `UseComponent` is added as a child of a `LabBody`, and can perform interactions either entirely by itself or with a hovered `InteractableArea` as a target. One of these might be used, for example, to add scooping functionality to a scoopula.

Any *potential* interaction that could occur is represented by an instance of the `InteractInfo` class, which has two main variables:
- `kind` is of the enum type `InteractInfo.Kind` and describes the input that will activate the interaction. Currently, there are two possible interaction kinds: `InteractInfo.Kind.PRIMARY` is a left mouse click, and `InteractInfo.Kind.SECONDARY` is a right mouse click.
- `description` is a string that describes what the interaction will do. This makes it possible to display button prompts that show what different interactions will do.

All of the interaction node types include a `get_interactions` function, which returns an array of `InteractInfo` representing all of the possible interactions it can perform at the moment. For example, let's say we have a knob that can be pulled with left click and pushed with right click, and is implemented using an `InteractableComponent`. Then our override of `get_interactions` would look like this:

```gdscript
func get_interactions() -> Array[InteractInfo]:
    return [
        # Represents a left click with the description "Pull knob"
        InteractInfo.new(InteractInfo.Kind.PRIMARY, "Pull knob"),

        # Represents a right click with the description "Push knob"
        InteractInfo.new(InteractInfo.Kind.SECONDARY, "Push knob"),
    ]
```

`Interactions` will call this function on every interaction node that is eligible to be interacted with, and will select the "best" interaction of each kind as a potential interaction target. When an interaction node becomes the potential target of an interaction, the `start_targeting` function will be called on it with the appropriate interaction kind. When the node is no longer a potential target of an interaction, the `stop_targeting` function will be called.

Returning to the pushable/pullable knob example, let's say we have two sprites, `up_arrow_sprite` and `down_arrow_sprite`, which should be made visible when the knob can be pulled or pushed, respectively. Then this might be handled like this:

```gdscript
# `kind` is the kind of interaction this has started being a potential target for.
# For example, if `kind` is `PRIMARY`, then this component has become the target for
# the left click interaction, so clicking left click would cause the knob to be pulled.
# This is called when the user starts hovering over the knob.
func start_targeting(kind: InteractInfo.Kind) -> void:
    match kind:
        InteractInfo.Kind.PRIMARY: up_arrow_sprite.show()
        InteractInfo.Kind.SECONDARY: down_arrow_sprite.show()

# Called when the user stops hovering over the knob.
func stop_targeting(kind: InteractInfo.Kind) -> void:
    match kind:
        InteractInfo.Kind.PRIMARY: up_arrow_sprite.hide()
        InteractInfo.Kind.SECONDARY: down_arrow_sprite.hide()
```

Finally, we have the `start_interact` and `stop_interact` functions, which are automatically called whenever the button is pressed or released, respectively (only if the node is currently a potential target). Note that once a button is pressed down, the target for that interaction will never change until the button is released, even if the user starts mousing over something else that would normally be interactable. This makes it possible to implement behavior that allows the button to be held down.

If the interaction is just supposed to activate immediately when the button is pressed, then this should just be handled in `start_interact`. For the knob example, it might be written like this:

```gdscript
func start_interact(kind: InteractInfo.Kind) -> void:
    match kind:
        InteractInfo.Kind.PRIMARY:
            # ... Code to pull the knob ...
        InteractInfo.Kind.SECONDARY:
            # ... Code to push the knob ...
```

There are a few differences between the other interaction node types to consider. I recommend looking at their code (in `interactable_component.gd`, `interactable_area.gd`, and `use_component.gd`) for a better understanding.
- In `UseComponent`, `start_interact` and `stop_interact` are instead called `start_use` and `stop_use`. This is to emphasize the fact this interaction is the object being "used" on something. However, this is kind of confusing, so it is subject to change.
- Most of the aforementioned functions in `UseComponent` (including `get_interactions`) take an additional `InteractableArea` argument denoting the are that the interaction will be performed on. For each `UseComponent` on the currently dragged object (yes there can be multiple `UseComponent`s on the same object), `Interaction` will call `get_interactions` for every `InteractableArea` currently overlapping the object and select the best ones.
- In order to access the object currently being dragged, you can use `Interaction.active_drag_component`, which will be null if nothing is being dragged. This is probably necessary in an `InteractableArea`, since its functions don't otherwise get passed the dragged object.

Since a `UseComponent` can act on *any* `InteractableArea`, it is sometimes useful to define `InteractableArea`s that don't provide any functionality themselves. For example, we might want to define a `SubstanceArea` node that can be used by any `UseComponent` to have access to a container:

```gdscript
class_name SubstanceArea
extends InteractableArea

# The `UseComponent` can access the associated `ContainerComponent` through this variable.
@export var container: ContainerComponent
```

Then we can define a `ScoopUseComponent` that allows us to left click to scoop from any container with a `SubstanceArea`:

```gdscript
class_name ScoopUseComponent
extends UseComponent

# Container associated with this object, which the substance will be scooped into.
@export var container: ContainerComponent

func get_interactions(area: InteractableArea) -> Array[InteractInfo]:
    if area is SubstanceArea: return [InteractInfo.new(InteractInfo.Kind.PRIMARY, "Scoop")]
    else: return []

# Since `get_interactions` only returns a `PRIMARY` interaction, we don't need to check what `kind` is.
func start_use(area: InteractableArea, _kind: InteractInfo.Kind) -> void:
    # Take 5 mL from the target container. We know for sure that `area` is a `SubstanceArea`,
    # since we checked in `get_interactions`.
    container.add(area.container.take_volume(5))
```


## Containers and Substances
Abstractly, a `ContainerComponent` node represents a container that can contain some amount of zero or more substances. Consider, for example, a flask. The simplified tree of a flask might look something like this:

```
○ Flask
│
└─○ ContainerComponent
```

Conceptually, a flask is an object that is also a container. So by convention, we put a `ContainerComponent` as a child of the flask's root node, and it becomes a container. But an object may also be *multiple* containers. Consider, for example, a (small) ice cube tray with four different compartments for water. While the ice cube tray is a single object, it has four distinct "containers" in it that don't spill into each other (assuming you don't overfill them). This might be represented like this:

```
○ IceCubeTray
│
├─○ ContainerComponent1
│
├─○ ContainerComponent2
│
├─○ ContainerComponent3
│
└─○ ContainerComponent4
```

The ice cube tray is still a single object, but it has four different containers in it, each of which can store its own set of substances. So we attach four different containers to the object as `ContainerComponent`s.

By itself, a `ContainerComponent` doesn't do very much. It's not in any way visible in the simulation, it can't be poured, and it can't be scooped. However, it *does* keep track of temperature and some form of turbulence (to allow mixing) and simulates behavior and interaction between the contained substances. It also provides a single interface for anything that wants to interact with a container in a generic way.

Substances themselves are represented with instances of classes derived from `SubstanceInstance` (TODO: this should be renamed to `Substance`, but that overlaps with the other existing old `Substance` class). A `ContainerComponent` has an array `substances` of `SubstanceInstance`s representing each continuous phase in that container. For example, let's consider how this might look when mixing salt and oil into a glass of water:
- Initially, the glass has a single water phase, and `substances` will have one element.
- If we add salt, there is now a water and salt phase, and `substances` will have two elements.
- If we start to mix the glass, then some of the salt will dissolve into the water. So the glass now has a saltwater phase and a solid salt phase. The water phase in `substances` is now replaced with saltwater, and the salt phase becomes smaller.
- Once all of the salt is mixed in, we're back to having only a single phase, this time of saltwater. `substances` will have one element.
- We then pour in some oil. Since oil and saltwater don't mix, they remain as two separate phases, and `substances` will have two elements.

We often want to make a deep copy of a substance. Since `SubstanceInstance` derives from `Resource`, one would *expect* that this should be done by calling `duplicate(true)` on the substance. However, `duplicate` does not properly duplicate member arrays and dictionaries, so it can't be used. Instead, `SubstanceInstance` has its own `clone` function, which by default returns `duplicate(true)` and should be overridden in any substance class that contains arrays or dictionaries that should be copied (for an example, see `solution_substance.gd`).

`SubstanceInstance` is effectively an abstract class, and should not be instantiated directly (this should be made actually abstract in Godot 4.5, which will add abstract classes). It also does not *directly* implement any of the dissolving or mixing behavior above. Let's say we have two substances `s1` and `s2` and a `ContainerComponent` called `c`. Then we can perform the following operations:
- `c.add(s1)` will add the substance `s1` to the container `c`. If `c` already has some of the same substance in it, then it the volume of `s1` will be added to that phase rather than being added as a separate phase.
- `c.take_volume(v)` will try to take up to `v` mL from the container and returns a `SubstanceInstance` of the substance taken.
- `s1.try_incorporate(s2)` will try to add the contents of `s2` to `s1` immediately. It should return true if `s1` successfully incorporated `s2`, and false otherwise. This is called in `ContainerComponent.add` to determine whether the new substance can be incorporated into any of the existing substances instead of being added to the end of the array.
- If `s1` is one of the substances in `c`, then `s1.process(c, delta)` is called every tick, allowing the substance to act on its own. It *is* acceptable for `process` to modify the contents of `c`, which is how things like mixing and chemical reactions should be implemented. `delta` is the same as the `delta` passed to `c`'s `_physics_process`.
- `s1.take_volume(v)` will return a new `SubstanceInstance` with a volume of *at most* `v` mL while also reducing the volume of `s1` by the amount taken. When overriding `take_volume`, it is your responsibility to ensure that the amount taken does not exceed the volume of `s1`.

## Camera System
Since this lab has been planned with the intent of simulating a real laboratory in which all objects and instruments are available for use all at the same time, multiple "workspaces" (i.e. how much of a scene can be seen in a monitor's viewport) are required. The `WorkspaceCamera` node has been added to allow users to switch between multiple "workspaces" using the A and D keys on their keyboard. As this project expands and more modules are added, more workspaces can be added to expand the size of a lab within any given module.

In some cases, the camera needs to zoom in and change position. This is handled using the `TransitionCamera` camera node. This camera should always be the active camera. Zooming the camera in and out does not happen automatically. When  hovering their mouse over an object that has the `ZoomSelectableArea` node attached, users are prompted to hit the Space bar on their keyboards which serves as an "inspect" button to allow for zoom in/zoom out functionality. The camera system utilizes other `Camera2d` nodes for the `TransitionCamera` to base its zoom and position properties off of. This is done by setting the `GameState.target_camera` to a specific `Camera2d`. For example, the Microwave has a camera node attached to it to represent what it looks like when zoomed in. When the `GameState.target_camera` is set to this camera, the `TransitionCamera` will know the zoom value and position, and transition to a zoomed in view of the Microwave. 

## Subscene System
The subscene system is a special type of Camera2D that provides an extremely close up view of an object. For example, when loading DNA samples into wells made in a gel mold, a subscene opens for users to view that process up close for better precision. Subscenes are shown in a box in  the middle of the screen rather than filling the whole viewport. Rather than being enabled using the `Camera2D.make_current` method, it is enabled via the `Subscenes` singleton. The `SubsceneCamera` explicitly dictates the size and scale of the subscene viewport through the `display_size` variable using local coordinates.

## Scoopula System
All scooping logic is held within the `UseComponent` node attached to the scoopula via the `scoopula_use_component.gd` script. The interactions are determined by the `get_interactions` functions. The left-click interaction is assigned to scooping from a conainer while the right-click interaction is assigned to dispending from the scoopula. When dragged over other objects, via the `start_use` function, the scoopula detects if the object has a `ScoopInteractableArea` node as one of its children as well as what kind of interaction the user would like to perform. (Only objects that can hold substances should have the `ScoopInteractableArea` node.) If object has a child `ScoopInteractableArea` node, users can left-click to scoop 0.1 mL of a substance from a container. The container's substance volume is reduced while the scooped substance is added to the scoopula's `substance` array. Users can right-click to dispense a substance from the scoopula. When dispensing a substance from the scoopula, as long as the target container is not full, the volume of the substance within the container increases while the `substances` array is cleared. This signifies the scoopula being completely emptied. 

## Scale System
All scale logic is held withing the `scale_interactable_area.gd` script. When other objects are dragged on top of it, the scale detects if the object has a `WeighInteractableArea` as one of its children. If this condition is satisfied, the scale's built-in screen displays the current weight of the container and all of its contents in milligrams. Pressing the tare button will set the weight to be displayed on the scale as 0.0g. Any substances added to a container while the it rests on top of the scale will be taken into account when displaying the weight. Users can zoom in on the scale for better visibility by clicking on it. This zoom-in feature is achieved by using the Camera System. To zoom out, users can press the Esc button.

## Pouring System
Objects that can have substances be poured into it must have a `PourInteractableArea` node attached, indicating that the object can be poured into. You must reference a `ContainerComponent` in the editor for each `PourInteractableArea` as in some cases, there can be multiple `ContainerComponent`s in one object. For example, each gel well would have its own `ContainerComponent`. Objects that have a `ContainerComponent` can also have a `PourUseComponent` attached. This allows a user to pick up that object, and by right clicking over an object's `PourInteractableArea`, can pour its substances (if it has any) into that receiving object. You can find examples of these 2 components in action by looking at the `Flask` scene since it can both receive and pour substances.

## Z-Index System
Because this project requires many objects to overlap with each other, a system to manage the z-indices of said objects has been added to the code. Objects with the `DepthManagerNode2D` node will have their z-index managed relative to other objects. The z-indices managed by the depth manager are divided into several [enum Layer]s, each of which has a range of z-indices that can be assigned. Layers can be assigned in the editor. Objects that are to be in the back of the scene such as cabinets and microwave are assigned the `Storage Back` Depth Layer with a z-index of 0. 

Objects in which users can see the inside of such as the inside of cabinets, the microwave, and imager are assigned the `Storage` Depth Layer with a z-index of 10-1990. The front of objects such as doors and objects sitting on the workbench are given the `Storage Front` Depth Layer with a z-index of 2000 and `Bench` Depth Layer with a z-index of 1020-3990 , respectively. Any object that a user can click to pick up and hold will always be assigned the the Held Depth Layer and have the frontmost z-index 4000. 

Managed objects are always given a z-index that is a multiple of 10, and their childr9en can use any z-indices in the range [-4, 5] relative to that. Negative z-indices are not managed by the depth manager, so they can safely be used for backgrounds.) Whenever any object is added to a layer, changes layers, or changes position in a layer, all other objects in that layer will be automatically re-assigned their z-index to retain their relative order.