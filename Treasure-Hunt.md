## 1. prototype the 3D world in the Unity editor
- add a big floor plane
- roughly place landmarks / obstacles / game objects
- (for now just use 3D cubes as placeholders for all this, just think about the space / organization)

## 2. prototype a capsule player controller
make a player object that we can control with WASD and/or Arrow Keys. You choose the complexity:

__OPTION A: if you don't need collision in your game,__ you can **reuse the simple controller we made in class**

__OPTION B: if you need collision detection,__ you could try using a [CharacterController](https://docs.unity3d.com/Manual/class-CharacterController.html) from the Unity Standard Assets

__OPTION C: or another way to move with collision detection,__ you could add a RigidBody, and update the controller we made in class to use .AddForce and .AddTorque. Something like:

     Rigidbody rb
     Start(){
       rb = GetComponent<RigidBody>();
     }
     Update(){
       rb.AddForce(new Vector3(10f,0,0));
     }


## 3. (optional) write a hint script
make a hint system that measures the player distance or position, and offers appropriate on-screen text clues. You could use UI text, or 3D text, and then have it appear when the player is close, like this for example:

     if ( Vector3.Distance(player.position, palmTree.position) > 10f ) { 
             uiText.text = "go West until the palm tree!"; 
     } else if ( player.position.z < -30f ) { 
             uiText.text = "you went too far south!"; 
     }
try to write at least **four (4) different hints** that appear at different places in the world

if you need to review how to use Text UI in Unity, [here's a video tutorial](https://www.youtube.com/watch?v=wlY5sRewfVQ) (or, you can parent a 3D Text Mesh to your camera, and that's kind of the same thing)

## 4. write a treasure script
lets us press [SPACE] near the treasure to win, with text that says "press [SPACE] to pick up treasure"... and then text changes to "you win!" after we pick up the treasure


## 5. art pass your prototype
when you are done prototyping with cubes/spheres, do an "art pass" and spend 1-2 hours in Blender to model some assets
- Model a boat or other kind of vehicle that makes sense to move around
- Model at least 4 more objects in Blender: 3 landmarks and 1 treasure object (a shipwreck? a duck-shaped rock? a palm tree? a giant floating apple? be as weird as you want, just as long as it's not too simple and not too complex and you made it yourself)
- NOTE: when you replace art assets in-game, just parent the Blender models to your prototype objects, and turn off the placeholder renderer... e.g. if you had a capsule character controller, then just parent your new .fbx model onto the player object, then turn off the capsule's mesh renderer... **you do NOT need to remake the entire object from scratch!**