examples from a previous semester:
- https://spencerpilarski.itch.io/week-3-homework-rube-goldberg
- https://kariomart.itch.io/rubego

## 1. make a test scene and test build
- build a scene where (1) a ball rolls down a ramp, then (2) bounces off the floor, and then (3) hits some dominos on a platform
	- to make something bouncey, you must set the ball to use a Physic Material with Bounciness = 1 and Bounce Combine = Maximum.
- test to see if it works
- once it works in the editor, build out to WebGL and see if it works in your browser (make sure you click "Build and Run")
	- (WHY? if there's problems with the build, you'll want to find out as soon as possible)
	
## 2. prototype a camera system to cut between viewpoints:
- create an invisible cube trigger object like we practiced in class
- create a Camera object, and then disable it (uncheck the checkbox on the Camera **component**)
          - do NOT uncheck the checkbox for the whole GameObject at the top of the inspector! that disables the entire GameObject
- translate this pseudocode, and **put the script on the trigger**:
<pre>
declare a public variable of type Camera called "myCamera"

OnTriggerEnter:
	set "enabled" on Camera.main to false
	set "enabled" on myCamera to true
</pre>
- test the script, see if you can trigger a camera change when the ball bounces off the floor
- now that you have a working camera trigger, you can just duplicate this gameObject to make a new one!

## 3. improve the camera system
if you want, code some additional functionality for your camera switching system...

- to make the camera follow an object, translate this pseudocode and add it to the camera script:
<pre>
declare a public variable of type Transform called "followTarget"

Update:
	if followTarget is not equal to null, then:
		// what's the formula to get a vector from point A towards point B?
		declare a variable of type Vector3 called "newForwardDirection", and set it equal to: the vector from myCamera's transform's position towards followTarget's position
		set myCamera's transform's forward equal to newForwardDirection
</pre>


## 4. spend 5 minutes to sketch (on paper) a plan for your rube goldberg machine
- feel free to watch rube goldberg machines on YouTube for inspiration
	- remember Unity's physics limitations: no soft bodies or cloths
- don't just build in the editor randomly, it will take longer! but also don't wait too long before building in the editor
- sketching is part of the design and development process
- **sketch the 3D shapes you plan to model in Blender**
- **where will your different cameras and camera triggers go?**


## 5. build your rube goldberg machine
- test often!
- you'll want to switch back and forth between Maya and Unity to fine-tune your Mesh Collider objects
- **when you are halfway done, do a test build in WebGL... trust me**
- hint: if you need to test the second half of your machine, you'll have to watch the first half of your machine over and over... unless you made a cheat code that could teleport a ball to a special position?

## 6. add a starting trigger and a finale
- let us press [SPACE] to start the whole thing... maybe pressing SPACE would move a door out of the way, and let a ball drop down? etc.
- when the last object reaches an ending, it should activate a trigger for some kind of finale... a big text object that says "THE END"? maybe it turns on a light? maybe it activates some particles? you decide

***

## formal requirements
- Your machine should begin when we press [SPACE]
- The whole 'machine' should have 7 phases / stages
- you must have at least 3 camera changes, using physics triggers (see Step 2)
- model at least four (4) 3D objects in Blender (slides? funnels? holes? ramps?)
- there should be some kind of finale, activated by a physics trigger
- BONUS: add school-appropriate music, [no OK Go](https://www.youtube.com/watch?v=qybUFnY7Y8w)