# EX No.5.2.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:07/12/2026

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

STEP-1: Initialize a New Design Workspace & Configure Units
Launch Autodesk Fusion 360 from your desktop or start menu and wait for the default Design workspace to load completely.

Click on the File menu in the top-left corner and select New Design (or press Ctrl + N on Windows / Cmd + N on Mac) to open a clean, untitled modeling canvas.

In the Browser tree on the left side of the workspace, expand Document Settings, hover over Units, and click the Change Active Units icon to verify that the unit system is set to Millimeter (mm) (or the unit standard specified in the input drawing), then click OK.

Confirm that Capture Design History is enabled (check for the parametric timeline bar at the bottom of the screen) so every sketch, extrusion, and feature can be edited later if needed.

STEP-2: Enter the Sketching Environment & Select a Reference Plane
Navigate to the Solid tab on the top toolbar, locate the Create panel, and click the Create Sketch icon.

Three orthogonal origin planes (XY, XZ, and YZ) will appear at the center of the workspace.

Click on the appropriate reference plane (such as the XY top plane for a base-up extrusion or the XZ front plane for a profile extrusion, depending on the primary orientation of the part in the input drawing) to align the camera orthogonally to the 2D sketch grid.

STEP-3: Draw, Constrain, and Dimension the 2D Base Profile
Use the 2-Point Rectangle, Line (L), Center Diameter Circle (C), and Arc tools from the Create panel to sketch the primary outer boundary, stepped profiles, cutouts, and internal hole features shown in the input figure.

Apply geometric constraints from the Constraints panel—including Horizontal/Vertical, Coincident, Concentric, Parallel, Perpendicular, and Tangent—to lock the sketch to the origin point and maintain geometric symmetry.

Select the Sketch Dimension (D) tool to assign exact lengths, widths, step heights, fillet radii, and hole diameters as specified in the engineering drawing. Verify that all sketch lines turn black, confirming the profile is fully constrained.

Use the Trim (T) tool under the Modify panel to remove any overlapping or unwanted construction segments so that a clean, closed blue-shaded profile remains.

Click Finish Sketch on the right side of the toolbar to exit the 2D sketching environment and return to the 3D solid modeling workspace.

STEP-4: Extrude the Base Profile & Construct Secondary 3D Features
Select the Extrude (E) tool from the Create panel in the Solid tab.

Click inside the closed 2D base profile(s) to select the region(s) for extrusion.

In the Extrude dialog box:

Set Profile Plane as the start condition and choose One Side or Symmetric under Direction.

Enter the exact Distance (thickness/height) specified in the input drawing.

Verify that Operation is set to New Body, then click OK.

Create Secondary Bosses, Ribs, Slots, and Cutouts:

Select the target planar face on the newly created 3D solid body and click Create Sketch.

Use Project (P) to reference existing edges of the 3D model, sketch the secondary feature profile, apply exact dimensions, and click Finish Sketch.

Use Extrude (E) with Operation set to Join (to add material such as bosses, webs, or ribs) or Cut (to remove material such as holes, slots, or pockets).

Apply Edge Fillets & Chamfers (if specified):

Select Fillet (F) or Chamfer from the Modify panel, pick the required edges, enter the radius or distance value from the drawing, and click OK.

Inspect & Save the 3D Solid Model:

Orbit around the model using the ViewCube in the top-right corner to verify all features match the input drawing.

Press Ctrl + S to Save your 3D solid model into your project folder (Fusion 360 requires a saved design file before generating a 2D drawing).

STEP-5: Switch from Design Workspace to 2D Drawing Workspace
Click the Workspace Switcher dropdown menu in the top-left corner (currently displaying Design).

Hover over Drawing and select From Design from the submenu.

In the Create Drawing dialog box:

Set Contents to Full Assembly (or select only the required visible solid body).

Under Drawing, select Create New, and under Template, choose From Scratch.

Set the Standard (ISO for First Angle Projection or ASME for Third Angle Projection), confirm Units are set to mm, and select an appropriate Sheet Size (such as A3 or A4), then click OK.

A new 2D drafting tab will open with the drawing border, title block, and the Base View placement tool automatically active.

STEP-6: Place the Base View & Generate Orthographic Projections
Place the Primary Base (Front) View:

Move your cursor onto the left/upper-left portion of the drawing sheet to preview the primary view.

In the Drawing View dialog box on the right, set Orientation to Front (or the primary view matching your input model), select Style as Visible and Hidden Edges (so internal holes and hidden edges appear as dashed lines), and adjust the Scale (e.g., 1:1 or 1:2) so all views fit comfortably within the sheet border.

Left-click on the sheet to place the Base View and click OK.

Generate Top, Side, and Isometric Projected Views:

Click the Projected View icon in the Create panel of the Drawing toolbar.

Click on the placed Base View to select it as the parent view.

Drag your cursor vertically downward (First Angle Projection) or vertically upward (Third Angle Projection) and click to place the Top View.

Drag your cursor horizontally to the right/left of the Base View and click to place the Side View.

Drag your cursor diagonally toward an open corner of the sheet and click to place an Isometric View for 3D visual reference, then press Enter (or click the green checkmark) to confirm all projected views.

Double-click the Isometric View and change its Style to Shaded or Visible Edges for visual clarity, then click Close.

STEP-7: Add Centerlines, Dimensions, and Finalize the Drawing Sheet
Mark Axes & Hole Centers:

Open the Geometry panel on the Drawing toolbar and apply Center Mark on all circular holes/arcs and Centerline between parallel edges of cylindrical or symmetrical features.

Apply Orthographic Dimensions:

Select the Dimension (D) tool from the Dimensions panel and place clear, well-spaced dimensions across the Front, Top, and Side views (overall length, width, height, step distances, hole diameters, and radii) matching the input specification.

Complete Title Block & Export Output:

Double-click the Title Block in the bottom-right corner to fill in the drawing title (EX No. 5.2), date, scale, and author details, then click Finish Properties.

Save the drawing (Ctrl + S) and export it via Export > Export PDF / Export Sheet as PNG (or take a clean screenshot) to attach under the OUTPUT section.

## INPUT
![image](https://user-images.githubusercontent.com/113594316/199412055-fa1f658d-65f4-42c2-9c3c-78c93512e905.png)

## OUTPUT
<img width="1145" height="790" alt="5 2" src="https://github.com/user-attachments/assets/af11b7e6-0633-42de-9cb0-9a6725ae814a" />




## RESULT:
Thus, the given 3D model is converted into orthographic view.
