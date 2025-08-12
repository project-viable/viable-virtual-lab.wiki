[Figma Link](https://www.figma.com/design/q68SI7K0ZArcseLH38bpGf/VirtualLab?node-id=0-1&t=wHiPnLSLYqLJF5uf-1)

[Experiment Sample - Gel Electrophoresis](https://docs.google.com/spreadsheets/d/1Cp7hTlVvCdI_kWBQRl0OopkodIewtsz0/edit?usp=sharing&ouid=110949167794164590018&rtpof=true&sd=true)

# How to these two documens
The Figma file contains the ux design. The left side is some general interactions that can be utilized in other experiments as well. The detailed explaination is documented below. The right side is special design for the zoomed in views for the Gel Electrophoresis experiment.

The excel sheet is an example of how we designed the Gel Electrophoresis experiment with the interactions in the Figma file.

When designing a new experiment, decide the object type for each lab equipment. Then go through the whole process to decide the two object interaction behavior and consequences. Finally, design the zoomed in views and special interactions that are customized to this experiment.

# Single Object
A lab equipment can be one of the following three types. If an equipment needs to be both grabbale and zoomable (e.g, the pipette), we suggest using a clickable badge to serve the zoom in purpose.

## Grabbable Object

e.g. Liquid Bottle, Graduated Cyclinder, Pipette

In general, we use a click to grab, click to drop interaction mechanism throughout the entire simulation.
If Object A is grabbable, it has a highlight outline when the user is hovering at the object, indicating something will happen if the user click at the object.

The user single click to grab the object. After this, the object moves with the cursor.

The user single click again to drop the object. We use physics engine in the game to make sure the object drops to the shelf instead of floating in the air.

## Zoomable Object

e.g. Microwave, Scale

The user can click on some zoomable objects to see detailed control panel. It follows the same interaction pipeline as the Grabbable Object. Single click will bring the user into the zoomed in view.

This interaction allows user to come back to the zoomed in view anytime. For example, the user drops the weight boat on the scale but forgets to tare. They can always go back to the zoomed in view to click "Tare".

## Static Object

e.g. DNA Rack, Imager

In contrast to above types of objects, there are some static objects. In this case, when the user hovers the object, there is no highlight outline.



## Clickable Badge
Clickable Badge refers to clickable component on an experiment equipment. It shows the status of the equipment and is clickable.
The badge is highlighted when the user hovers on it. When the user is grabbing the equipment, the badge stays visible as a reminder.

Designer needs to specify the following properties:
```
1. Appear timing
2. Disappear timing
3. Click action triggers
    3.1 Zoomed in view
```

## Status Indicator
Status indicator is not clickable, attached to an experiment equipment.

Designer needs to specify the following properties:
```
1. Appear timing
2. Disappear timing
```

# Two Object Interaction

## Single Action
When the user is hovering at Obj B while holding Obj A , the Obj B will be highlighted if A and B can interact with each other. The user single click when Obj B is highlighted to trigger the interaction.

If the interaction does not trigger a snap consequence (expalined below), the user still holds Obj A after the interaction.


## Incremental Action
Incremental action happens when the user is holding some powder or liquid that requires measurement with the second object. Examples including measuring the volumn of liquid with graduated cyclinder and wighting the power with a scale.

Incremental action means that user can hold down left click to keep dropping liquid or powder until the amount is correct. A single click drops one unit. Holding down left click drops one unit per second.

# Interaction Consequences
When two objects interact with each other, the interaction can trigger the following cases. More than one case can be triggered at the same time (e.g. zoom in and snap).

## Zoom in view
Zoom in view gives user a better view for details on the equipment to support better interactions like clicking the control panel.

One equipment can have multiple zoom in view from different perspectives like front view and top down view. The Obj A that the user is holding decides what zoom in view to enter by default, depends on real world interaction. For example, if the user is holding a bottle of liquid, indicating they want to pour the liquid into the equipment, we may enter the front view by default so that the user can tell the liquid level.

The user can click the Back button or press ESC key to go back to the main view.

## Visibility
Visibility refers to when the user pick up some thing from Obj B to attach the Obj A that they are holding. An example would be when the user wants to pick up a pipette tip to the pipette.


## Full Screen Alert
This happens when the user interacts with the trash bin. The full screen alert will let the user confirm their action. When the full screen alert is triggered, other area is not clickable. The user needs to deal with the alert first.

## Snap and Disassemble
Snap consequence when the user wants to assemble something. For example, when they need to put a weight boat on top of a scale.
The snap consequence brings the Obj A to the desired position automatically, as long as the user triggers the interaction with in the colliding area with Obj B highlighted. After the Obj A is snapped to Obj B, the cursor is free.

After the snap consequence, A becomes a child object of B. This means, A follows B's behavior if the user clicks B (e.g. the user can grab both A and B by clicking B).

Disassemble action only happens in the main view. If the user hovers on the Obj A, only A is highlighted. They can click to grab A and move it out of Obj B to disassemble it. 

## Notification
Notification confirms the user's action when it is not visually obvious.




