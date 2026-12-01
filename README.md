# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date :

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 


## PROCEDURE (AUTODESK FUSION 360) 

Step 1: 

 Modeling the Base Plate 
Open Autodesk Fusion 360 and create a new design. Click on Create Sketch and select the XY Plane (Top Plane).
Use the Slot tool (or draw two circles of radius R18 connected by lines) to create the base plate profile with an overall length/width of 56 mm.  
PNG 
Inside the circular ends, sketch two concentric circles, each with a diameter of 
ϕ16 mm.  
PNG 
Click Finish Sketch. 
Press E (Extrude), select the base profile (excluding the holes), and extrude it upwards by 8 mm to form the base plate.  PNG 


<img width="743" height="400" alt="image" src="https://github.com/user-attachments/assets/239be4d6-312c-4382-9397-02ab0f854c29" />

Step 2: 

 Modeling the Vertical Column and Applying Chamfer (Two Distances Mode) 
Select the top face of the base plate and click Create Sketch.
Draw a rectangle for the vertical column with a width of 40 mm positioned centrally, extending up to a height/depth reference of 32 mm.  
PNG 
Click Finish Sketch. 
Press E (Extrude), select the rectangular profile, and extrude it upwards by 32 mm.  
PNG 
Apply Chamfer in Two Distances Mode: 
Go to the top toolbar and navigate to Modify > Chamfer. 
Click on the specific edge(s) of the vertical column where the chamfer needs to be applied. 
In the Chamfer dialog box, change the Type dropdown selection from Equal Distance to Two Distances. 
Enter the required Distance 1 and Distance 2 values according to your specification, and click OK.

<img width="742" height="362" alt="image" src="https://github.com/user-attachments/assets/26cce4e3-7669-4581-a504-14ef332367c0" />


Step 3: 
 Modeling the Central Rib (Web) 
Construct a mid-plane (or select the YZ Plane passing through the center of the model) and create a sketch on it. 
Sketch a triangular rib profile connecting the base plate and the vertical column, matching the thickness reference of 12 mm.  PNG 
Click Finish Sketch. 
Press E (Extrude), set the direction to Symmetric, and enter an overall thickness of 12 mm to create the supporting web.  PNG 
  
<img width="747" height="456" alt="image" src="https://github.com/user-attachments/assets/94768e53-cdd1-4854-a4d6-c53d8db17f40" />

Step 4: Modeling the Horizontal Extension Arm 

Select the front vertical face of the column and click Create Sketch.
Draw the extension arm profile with a width of 32 mm and a thickness of 10 mm, extending outward by 32 mm.  PNG 
Click Finish Sketch. 
Press E (Extrude), select the profile, and extrude it to form the connecting arm.  
PNG 


Step 5: Modeling the Top Cylindrical Boss and Through-Hole Select the top face of the horizontal extension arm and click Create Sketch. 

Draw a circle with a diameter of 
ϕ30 mm.  
PNG 
Click Finish Sketch, press E (Extrude), and extrude it upwards by 10 mm to form the cylindrical boss.  
PNG 
Select the top face of this newly created cylinder and click Create Sketch. 
Draw a concentric inner circle with a diameter of 
ϕ20 mm.  
PNG 
Click Finish Sketch, press E (Extrude), and drag the profile downward through the component to create the through-hole (Cut operation).  
PNG

<img width="748" height="362" alt="image" src="https://github.com/user-attachments/assets/95a2a972-6dd8-4404-93f5-a4f52e2292a3" />

Step 6: Review and Save 

Inspect the completed 3D model using the Orbit tool to ensure all dimensions, features, and the two-distance chamfer are accurately implemented.  
PNG 
Press Ctrl + S (or Cmd + S) to save your design to your Fusion 360 project folder. 


## Output:

<img width="520" height="387" alt="image" src="https://github.com/user-attachments/assets/187294c4-ca57-4be1-a17d-0bd550d16362" />

<img width="1010" height="716" alt="Screenshot 2026-12-01 191238" src="https://github.com/user-attachments/assets/c84a5bd0-83ad-4594-b658-07cb6ee58a64" />

RESULT: 
 Thus the given sketch is drawn and drafted using fusion 360


## RESULT: 
Thus, the 3D model is created from given isometric drawing.


