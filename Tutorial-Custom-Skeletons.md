[[ https://raw.githubusercontent.com/furylynx/MAE/master/mae_droid_large.png | alt=MAE Logo | height = 100px ]] 
***
[[Home|Home]] > [[Tutorials|Tutorials]]

## Custom Skeletons

The movement analysis engine allows developers to use custom skeletons in order to represent other object or to have a more detailed human body representation. Generating a custom skeleton requires some steps to perform:
 (1) A skeleton hierarchy is required
 (2) Bones to be regarded by the engine must be specified (defined between any two joints of the skeleton)
 (3) Labanotation column definitions are needed


###(1) a skeleton hierarchy

A skeleton consists of joints which follow a hierarchy (e.g. left shoulder is the parent of the left elbow which is the parent of the left hand). Such a hierarchy is required when using a custom skeleton.

If you want to easily use the bvh_controller, bvh restrictions should be considered. They imply that each joint that defines a new position (this means it is not a dummy joint) can have only one child. To represent several children, the same amount of dummy joints at the parent's position should be introduced. Besides, end joints (e.g. left hand) should have a dummy child on the same position.

A hierarchy_element of a hierarchy is defined by its id. Furthermore, the name of the joint can be set to be easily used by the bvh_controller.

To allow the generation of a torso basis (required for the laban_sequence_generator), torso joints must be marked as such. These joints should be joints that are part of the rigid body of the torso. If no torso joints are available, a torso basis must be provided for every frame (and the fl_skeleton_controller must be used manually to generate a fl_skeleton from the general_skeleton).


###(2) bones to be regarded

In order to define acting body parts that shall be regarded, bones must be defined and given to the movement_controller. Each bone describes a connection between two joints defined by the skeleton hierarchy. It can combine two neighboured joints, but is not restricted to this. This means that a bone can also describe a fictional bone between two joints (such as "left arm" from shoulder to hand). Bones can have a middle joint which allows the bone to be positioned "place middle" (see Labanotation). "Place middle" means that the ending joint of the bone is near the beginning joint (e.g. left hand on left shoulder).

Bones are defined by their id and also have a name and the id's of the connected joints (2 for a "normal" bone and three for a bone including one or more joints).


###(3) column definitions (the column in which the movement is written)

The id of the column also defines which body part's movement is written to the column. It must be the same id as the bone whose movement is meant to be printed.
The pre-sign is the pre sign that is used to describe the column in the Labanotation's way.


###The sample

Code illustrating the usage of custom skeletons will be posted soon.