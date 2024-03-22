If you'd like to try out this program, feel free to try on the demo avatar.    
https://vrchat.com/home/avatar/avtr_519621b9-9f8b-4b89-8248-09e186f765b3  
Click "Switch to Avatar" and load VRCHAT  

# Prerequisites  
Unity, VRCHAT Creator Companion + VRCHAT SDK, and a **humanoid** VRCHAT Avatar 


# 1. MAKE A BACKUP OF YOUR AVATAR
![image](https://github.com/TahvoDev/AXHaptics/assets/100007692/7dbf54d0-d64f-4983-ac37-020922c93fba)  


# 2. Enable VRCFury
Enable VRCFury through the VRCCC Package Manager
![image](https://github.com/TahvoDev/AXHaptics/assets/100007692/f68749f8-7232-4108-b359-177c5f4c6c27)  

![image](https://github.com/TahvoDev/AXHaptics/assets/100007692/e4b14e17-ba62-40dd-8076-1d2af2d3c232)


From: https://vrcfury.com/download
# 3. Load VRCHAT Avatar and Import Prefab  
[Download Latest Prefab](https://github.com/TahvoDev/AXHaptics/releases/download/latest/AXHaptics.unitypackage)   
Drag and drop prefab into assets and import.  
![image](https://github.com/TahvoDev/AXHaptics/assets/100007692/9c954146-5370-439b-9075-2a8784a27834)

Drag AXHaptics prefab into scene at 0,0,0 (the center of your avatar). To see the blue capsules, enable "gizmos" visibility.  
![image](https://github.com/TahvoDev/AXHaptics/assets/100007692/7c7456ef-0ba2-4a50-bb75-64715cda52ee)  

# 4. Copy Colliders
Right Click AXHaptics -> Unpack Prefab  
![image](https://github.com/TahvoDev/AXHaptics/assets/100007692/0a527ee2-ffc9-4bb4-b667-63252f3be5be)
Copy the prefab directly under your avatar, same game object as the avatar descriptor.   
![image](https://github.com/TahvoDev/AXHaptics/assets/100007692/e1497fec-5d80-477d-92da-e8e96af30103)

Each component inside AxHaptics should have a VRC Contact Receiver and VRCFury Armature Link. The "Link To" should align to a corresponding bone on your humanoid avatar. Otherwise, find the closet bone and assign it. The "shoulder" bones may be missing for example, so you can assign these to the highest chest bone. 
![image](https://github.com/TahvoDev/AXHaptics/assets/100007692/e3451b32-4d0a-4f9e-be06-f03d84458917)  

# 5. Scale/Position Colliders
The capsules are likely not in alignment with the body yet. Each capsule is a VRC Contact Receiver. Think of these like hitboxes for your trackers. 
Edit the radius position of each one until you are happy with how they are placed on your avatar.  
![image](https://github.com/TahvoDev/AXHaptics/assets/100007692/20e54414-7145-4caa-8a9b-139e31cef846)  
 
Just keep in mind they are set to attach to the bone in the "Link To (Avatar)" Armature Link, so they will follow that part of the body.  
Feel free to edit the collision tags to determine what can interact with your haptics.  
![image](https://github.com/TahvoDev/AXHaptics/assets/100007692/b0e0529c-0a14-4c7d-83fb-fd960539f298)  

For more information see here: https://creators.vrchat.com/avatars/avatar-dynamics/contacts/  

### Tips
- Work on one side of the body first, then copy your values over to the other side and invert the sign on the X coordinate. 

Adjusted Colliders 
![image](https://github.com/TahvoDev/AXHaptics/assets/100007692/ddaf5d4f-fc03-4f6c-b0da-0275e3c4efe6)  

# 6. (OPTIONAL/EXPERIMENTAL) Proximity Colliders 
Still a WIP. Changes the parameter to scale haptic intensity based on how close the contact is to the center of your receiver. 
Change "Receiver Type" to Proximity. Change "Touched" to "Proximity" in the Parameter 
![image](https://github.com/TahvoDev/AXHaptics/assets/100007692/026b6661-1da0-446e-87d7-e546f5c718c3)

# 7. (OPTIONAL) Disable Colliders 
If you want to avoid having so many colliders, untick this box for each one that you don't need. I recommend keeping them in your avatar file though if you get more nodes. 
![image](https://github.com/TahvoDev/AXHaptics/assets/100007692/1bf97307-e84d-47d3-ac42-dbc7d92c574b)  

# 8. Build and Test

Build/test your avatar as normal and load VRCHAT. You can see your colliders with Radial Menu -> Options -> Avatar Overlay.  
The yellow ones are your VRCHAT default colliders and the blue are VRC Contact Receivers. Green colliders are activated. 
Remember you can disable self-collision or enable/disable collision with specific body parts in Step 5 using the VRC Contact Receiver settings. 
 
It's possible you may have more blue colliders if your avatar has other VRC Contact Receivers.  
Move around and ensure your colliders move with you properly. Once you are happy, go ahead and upload. 

![image](https://github.com/TahvoDev/AXHaptics/assets/100007692/0d35ccc8-cccc-464a-9583-80be84c72f2a)
![image](https://github.com/TahvoDev/AXHaptics/assets/100007692/30855d35-6879-4934-aeb5-80df05f15e0c)


# VRCFury Error

You specific avatar may not have certain bones the prefab expects. To fix this, link it to the nearest relevant bone on your avatar.    
You can see all the bones your avatar has by selecting the FBX and going to configure.   



