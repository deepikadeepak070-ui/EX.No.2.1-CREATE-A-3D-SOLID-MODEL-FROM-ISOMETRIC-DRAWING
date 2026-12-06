# EX.No.2.1  CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date:

## AIM
To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE

1. **Start Base Sketch:** Click **Sketch > Create Sketch** and select the **Front (XZ) Plane**.
2. **Draw Main Body Rectangle:** Select **Sketch > Rectangle > Center Rectangle**, click the origin, press **Tab**, enter **100 mm** (width) and **50 mm** (height), click to place, and click **Finish Sketch**.
 <img width="1280" height="460" alt="image" src="https://github.com/user-attachments/assets/35d4909e-98c9-44f1-b967-e4fd31cc46e9" />

3. **Extrude Main Body:** Click **Extrude**, select the **100 mm × 50 mm** rectangle profile, enter **30 mm** (**15 + 15 mm** depth), and press **Enter**.
4. **Start Front Face Sketch:** Click **Sketch > Create Sketch** and select the **front face** of the extruded rectangular block.
5. **Draw Front Cylindrical Boss:** Select **Sketch > Circle > Center Diameter Circle**, pick the center point on the front face, enter **50 mm** (**ø50**), and Click **Finish Sketch**.
6. **Extrude Front Cylinder:** Click **Extrude**, select the **50 mm** **circle profile**, enter **20 mm** distance, and press **Enter**.
7. **Start Top Surface Sketch:** Click **Sketch > Create Sketch** and select the **top face** of the main rectangular block.
8. **Draw Top Features:** Sketch the top-surface elements shown in the isometric view:
* A **ø20 mm** circle on the right side (offset **15 mm** from the back/right edges as dimensioned).
* The central stepped/angled block profile with the **45°** inclined face.
* The small rectangular pad on the left side (**15 mm** width).
  <img width="1280" height="512" alt="image" src="https://github.com/user-attachments/assets/e009053f-4a7d-423a-a7d0-5b64a9baff44" />

* Click **Finish Sketch**.


9. **Extrude Top Features:** Click **Extrude**, select each sketched top profile, enter its respective height (**10 mm** for the top projections as indicated on the right side), and press **Enter**.
10. **Verify & Save:** Inspect the final 3D solid model against the isometric drawing and save the file.

## INPUT
![image](https://user-images.githubusercontent.com/113594316/198495472-9a69edb1-f0c6-470c-b9ae-fe282fa6a678.png)

## OUTPUT
<img width="1230" height="546" alt="image" src="https://github.com/user-attachments/assets/8b5bc07f-271f-44dd-861e-98a9f5d66a71" />


<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/2e10b10f-6d06-4880-9d5f-206155112c39" />



## RESULT: 
 Thus, the 3D model is created from given isometric drawing.
