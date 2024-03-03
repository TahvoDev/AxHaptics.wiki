If you'd like to try out this program, feel free to try on the demo avatar.    
https://vrchat.com/home/avatar/avtr_519621b9-9f8b-4b89-8248-09e186f765b3  
Click "Switch to Avatar" and load VRCHAT  

# Prerequisites  
Unity, VRCHAT Creator Companion + VRCHAT SDK, and a **humanoid** VRCHAT Avatar 


# 1. MAKE A BACKUP OF YOUR AVATAR
![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/11499ffb-5a13-42d6-8fb8-21e2b38c4cf4)

# 2. Enable VRCFury
![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/4142e55b-4352-4e38-ac11-f890483296d7)  
Enable VRCFury through the VRCCC Package Manager

# 3. Load VRCHAT Avatar and Import Prefab  
![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/025ef1d3-1464-4b8d-9dc7-cfc264f4e434)  
[Download Latest Prefab ](https://github.com/TahvoDev/AXHaptics/releases/download/latest/AXHaptics.unitypackage). Drag and drop prefab into assets and import  

# 4. Copy Colliders
Drag AXHaptics prefab into scene at 0,0,0 (the center of your avatar). To see the blue capsules, enable "gizmos" visibility.  
![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/ff256cc3-3648-4398-bda9-fea5962c879a)  
Right Click AXHaptics -> Unpack Prefab  
![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/7ae03a66-b563-4a5c-8921-aa7704575a00)  
Copy all the colliders from the prefab directly under your avatar, same game object as the avatar descriptor.   

![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/3be4ad5a-c287-48b2-87e0-fb80b2a505cf)  
Each component should have a VRC Contact Receiver and VRCFury Armature Link. The "Link To" should align to a corresponding bone on your humanoid avatar. Otherwise, find the closet bone and assign it.  
![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/af198707-300f-4246-86b3-6eb7a29b703b) 
# 5. Scale/Position Colliders

The capsules are likely not in alignment with the body yet. Each capsule is a VRC Contact Receiver. Think of these like hitboxes for your trackers. 
Edit the radius, position and scale of each one until you are happy with how they are placed on your avatar.  
Just keep in mind they are set to attach to the bone in the "Link To (Avatar)" Armature Link, so they will follow that part of the body.  
Feel free to edit the collision tags to determine what can interact with your haptics.  
For more information see here: https://creators.vrchat.com/avatars/avatar-dynamics/contacts/  

### Tips
- Work on one side of the body first, then copy your values over to the other side and invert the sign on the X coordinate. 
![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/d5dadbcc-6c91-4a17-805b-860d9a7fdcb6)
![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/cd48b3ec-0f72-4521-8d34-fb2770b08d7a)
Adjusted Colliders 
# 6. (OPTIONAL/EXPERIMENTAL) Proximity Colliders 
Still a WIP. Changes the parameter to scale haptic intensity based on how close the contact is to the center of your receiver. 
Change "Receiver Type" to Proximity. Change "Touched" to "Proximity" in the Parameter 
![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/dc7af565-8fa5-4ff5-b343-36405a9f1909)
# 7. (OPTIONAL) Disable Colliders 
If you want to avoid having so many colliders, untick this box for each one that you don't need. I recommend keeping them in your avatar file though if you get more nodes. 
![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/e5261fc4-4692-45a7-b753-101778cc1389)
# 8. Build and Test

Build/test your avatar as normal and load VRCHAT. You can see your colliders with Radial Menu -> Options -> Avatar Overlay.  
The yellow ones are your VRCHAT default colliders and the blue are VRC Contact Receivers. Green colliders are activated. 
Remember you can disable self-collision or enable/disable collision with specific body parts in Step 5 using the VRC Contact Receiver settings. 
 
It's possible you may have more blue colliders if your avatar has other VRC Contact Receivers.  
Move around and ensure your colliders move with you properly. Once you are happy, go ahead and upload. 
![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/0b3f86e8-79d6-476a-b3de-676d5fadf688)
![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/8247cc1c-13e7-431a-8078-6502a6e86f27)


# VRCFury Error
![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/27a42722-4602-48a5-b4bc-56c1300d84f3)  
You specific avatar may not have certain bones the prefab expects. To fix this, link it to the nearest relevant bone on your avatar.    
You can see all the bones your avatar has by selecting the FBX and going to configure.   
![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/016a6747-6776-44cc-aaa0-c7cae12ec531)
![image](https://github.com/TahvoDev/AxHaptics/assets/100007692/ff1bc1c6-7173-434a-bc4a-c36df52f3f31)


