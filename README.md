# EX No.4.2. CUT SECTION OF SOLIDS
## DATE: 06/11/2026

## AIM: 
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
1. Open Autodesk Fusion 360 and save a new design named EXP4.2 in the Design workspace under the Solid tab. Click Create Sketch and select the Front plane (XZ plane) as the sketch plane, so the glass profile lies in the vertical plane with the Z axis running up.
2. Use the Line tool to draw a vertical construction line along the Z axis through the origin, which will act as the axis of revolution. Then draw a horizontal line at the bottom of the sketch for the base of the glass. Apply the Sketch Dimension tool to fix the overall height of the profile at 3.52mm.
 <img width="697" height="540" alt="midpoint line" src="https://github.com/user-attachments/assets/1b78d9a4-8fc1-4546-9da0-9b3f2953cd5f" />

3. Use the Line tool to draw a thin, slightly sloped line from the edge of the base towards the stem, which forms the foot of the glass. Apply the Sketch Dimension tool to set the horizontal length of the base at 1.366mm from the stem. Dimension the small edge thickness of the base plate as 0.123mm.
4. Use the Line tool to draw a vertical line upward from the base plate to form the stem. Apply the Sketch Dimension tool to set the stem height at 1.501mm from the base line. Apply Vertical and Coincident constraints so that the stem stands straight and its end points join the base plate.
5. Use the Center Diameter Circle tool to create a reference circle, and then use the Three-Point Arc or Center-Point Arc tool to draw the outer curve of the bowl from the top of the stem up to the rim. Apply the Sketch Dimension tool to give the outer arc a diameter of Ø4.522.
 <img width="536" height="443" alt="circlr" src="https://github.com/user-attachments/assets/3215d5de-2f9d-4660-be97-a2562f60252e" />

6. Apply a Coincident constraint to join the start of the arc to the top of the stem.
7. Use the Center Diameter Circle tool with the same center point and use the arc tool to draw the inner curve of the bowl parallel to the outer arc. Apply the Sketch Dimension tool to give the inner arc a diameter of Ø4.226. The difference between the two diameters gives the wall thickness of the glass. Join the two arcs at the rim with a short Line so that the profile becomes a closed shape.
8. Apply the Sketch Dimension tool to locate the center point of the arcs at 0.721 units horizontally and 1.986 units vertically from the reference point. Add a Concentric constraint between the inner and outer arcs so that they share the same center.
<img width="663" height="387" alt="concentric" src="https://github.com/user-attachments/assets/a430fd34-42fb-492c-a541-8fe33b3a48ec" />

9. Add Coincident, Vertical, and Horizontal constraints wherever lines or end points are still free. Check that all sketch lines turn from blue to black, which shows that the sketch is fully constrained, and then click Finish Sketch. The closed outline will be shaded blue as the profile.
10. Go to Create > Revolve. For Profile, select the closed sketch profile. For Axis, select the vertical centerline through the origin. Set the Type to Full (360°) and click OK. This produces the solid wine glass body with the bowl, stem, and circular base. The timeline records this feature as Revolve1.
<img width="633" height="665" alt="revolve" src="https://github.com/user-attachments/assets/db850783-6ee2-46b8-bc63-6ae6a46c4d61" />

11. Go to Modify > Fillet. Select the sharp circular edge where the stem meets the underside of the bowl. Enter a small radius value so that the sharp corner becomes a smooth, flared transition, and click OK. The timeline records this feature as Fillet1.
<img width="662" height="687" alt="fillet 1" src="https://github.com/user-attachments/assets/8ba3405f-9ebe-4a65-8924-d039184294f9" />
<img width="556" height="423" alt="fillet 2" src="https://github.com/user-attachments/assets/835a60ea-12fa-489c-ac1c-4129eaa8b039" />

12. Go to Modify > Fillet again. Select the circular edge where the stem meets the top of the base. Enter a suitable radius to blend the stem smoothly into the foot of the glass, and click OK. The timeline records this feature as Fillet2.
13. Use the ViewCube and Orbit tools to inspect the glass from different angles and confirm that the fillets are smooth. Optionally, apply a glass Appearance to the body for a realistic look. Finally, save the design using File > Save.
<img width="652" height="717" alt="Screenshot 2026-11-29 113518" src="https://github.com/user-attachments/assets/6ad29264-05c4-4ab2-aa0e-db31771e7121" />

14. Select Drawing → From Design to generate the engineering drawing of the completed model. Choose the required sheet settings and place the necessary orthographic views on the drawing sheet.
<img width="322" height="356" alt="drawing" src="https://github.com/user-attachments/assets/c510e385-2a12-4738-85a7-d01d081672e2" />

15. Finally, save the completed 3D model and its engineering drawing using the appropriate file name.

## RESULT:
<img width="731" height="710" alt="Screenshot 2026-11-29 113640" src="https://github.com/user-attachments/assets/da7ffc9e-58f4-4914-b83a-17727749b9c3" />
<img width="1097" height="776" alt="4 1 drawing" src="https://github.com/user-attachments/assets/a3f3f4a3-d4e6-4187-81d3-b9068d517e8d" />


## OUTPUT:
Thus, the cut section for solid model is created.


