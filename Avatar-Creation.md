If you'd like to try out this program, feel free to try on the demo avatar.    
https://vrchat.com/home/avatar/avtr_519621b9-9f8b-4b89-8248-09e186f765b3  
Click "Switch to Avatar" and load VRCHAT  

# Prerequisites  
Unity, VRCHAT Creator Companion + VRCHAT SDK, and a **humanoid** VRCHAT Avatar 


# 1. MAKE A BACKUP OF YOUR AVATAR


# 2. Enable VRCFury

Enable VRCFury through the VRCCC Package Manager

# 3. Load VRCHAT Avatar and Import Prefab  

[Download Latest Prefab ](https://github.com/TahvoDev/AXHaptics/releases/download/latest/AXHaptics.unitypackage). Drag and drop prefab into assets and import  

# 4. Copy Colliders
Drag AXHaptics prefab into scene at 0,0,0 (the center of your avatar). To see the blue capsules, enable "gizmos" visibility.  

Right Click AXHaptics -> Unpack Prefab  

Copy all the colliders from the prefab directly under your avatar, same game object as the avatar descriptor.   


Each component should have a VRC Contact Receiver and VRCFury Armature Link. The "Link To" should align to a corresponding bone on your humanoid avatar. Otherwise, find the closet bone and assign it.  

# 5. Scale/Position Colliders

The capsules are likely not in alignment with the body yet. Each capsule is a VRC Contact Receiver. Think of these like hitboxes for your trackers. 
Edit the radius, position and scale of each one until you are happy with how they are placed on your avatar.  
Just keep in mind they are set to attach to the bone in the "Link To (Avatar)" Armature Link, so they will follow that part of the body.  
Feel free to edit the collision tags to determine what can interact with your haptics.  
For more information see here: https://creators.vrchat.com/avatars/avatar-dynamics/contacts/  

### Tips
- Work on one side of the body first, then copy your values over to the other side and invert the sign on the X coordinate. 

Adjusted Colliders 
# 6. (OPTIONAL/EXPERIMENTAL) Proximity Colliders 
Still a WIP. Changes the parameter to scale haptic intensity based on how close the contact is to the center of your receiver. 
Change "Receiver Type" to Proximity. Change "Touched" to "Proximity" in the Parameter 

# 7. (OPTIONAL) Disable Colliders 
If you want to avoid having so many colliders, untick this box for each one that you don't need. I recommend keeping them in your avatar file though if you get more nodes. 

# 8. Build and Test

Build/test your avatar as normal and load VRCHAT. You can see your colliders with Radial Menu -> Options -> Avatar Overlay.  
The yellow ones are your VRCHAT default colliders and the blue are VRC Contact Receivers. Green colliders are activated. 
Remember you can disable self-collision or enable/disable collision with specific body parts in Step 5 using the VRC Contact Receiver settings. 
 
It's possible you may have more blue colliders if your avatar has other VRC Contact Receivers.  
Move around and ensure your colliders move with you properly. Once you are happy, go ahead and upload. 



# VRCFury Error

You specific avatar may not have certain bones the prefab expects. To fix this, link it to the nearest relevant bone on your avatar.    
You can see all the bones your avatar has by selecting the FBX and going to configure.   



