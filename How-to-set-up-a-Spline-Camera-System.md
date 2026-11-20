# Setting up a Spline Camera

### Step 1
Drag and place a BP_Camera_Trigger_Space into your level.
### Step 2
Adjust the size and bounds of the trigger space by moving the start and end points, as well as the width and height in the bounds tab under details.

### Step 3
Under details press the "Make Spline Camera" button under the tools tab.

Or manually place a spline camera by pulling a [[BP_Spline_Camera]] from the content browser and setting the "Linked Spline Camera" variable under the trigger space to the placed spline camera.

### Step 4
Select the spline point coming from the front of the camera and move it to create the path. You can also create additional points by holding alt and moving the point.
If you walk into the trigger space with your character now, the camera should transition to the spline camera and move along the path as you do, but it probably wont face towards your character as this happens.
### Step 5
Adjust parameters under [[BP_Spline_Camera]] until the desired easing and rotation is achieved, see parameter info under the [[BP_Spline_Camera]] page.