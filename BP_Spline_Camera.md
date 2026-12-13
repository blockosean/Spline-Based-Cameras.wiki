## Preview
* **Preview Camera Movement**: Enables camera preview in editor
* **Preview Percentage**: Previews where the spline camera will be at a specific percentage [Requires Preview Camera Movement to be enabled]

## Properties
* **Look At Subject**: The camera will face towards the player character.
* **Camera Rotation Offset:** The offset of the camera's rotation, by default (without Look At Subject enabled) the camera faces in the direction of movement.
* **Camera Easing:** Determines how hard the camera tries to move to where it should be. i.e a value of 0.05 gives the camera a bit of give when the player starts and stops, while a value of 1 makes the camera move exactly with the player.
* **Blend Time:** The time it takes for the camera to transition between the player's and the spline camera.
* **Blend Style:** The easing style of the transition.
* **Blend Exponent:** Used by certain blend functions to control the shape of the easing curve.
* **Frames Per Second:** The refresh rate of the camera's movement and rotation.