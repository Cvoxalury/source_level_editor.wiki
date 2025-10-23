`Source Level Editor 2.104`
<H4>Tool overview</H4>
The Rotation Pivot allows for rotating the selection around an arbitrary point that you can see and move in both 2D and 3D Views.<br>The regular way a selection rotates is around the center of its bounding box; in some cases, particularly when trying to precisely align model props, it is desirable to use the pivot - such as when aligning doors, furniture, levers, vehicles, etc.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/9caf4a25-5525-4cb1-8125-8f16f13d7446" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>It can be turned on and off by using the toolbar button with a red "P" and a yellow arrow (seen above), using the hotkey <b>Alt + R</b>, or through <b>Map->Use Rotation Pivot</b>.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/1f280ea0-cb8d-4365-80ba-1a6a868af8bb" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>When the Pivot is enabled, it will render in 2D Views as a crossed circle.
<br>When using the transform selection mode in 3D Views (toggled by pressing <b>X</b>), the Pivot renders as a red sphere.
<br>It starts at 0, 0, 0 XYZ coordinates and can be moved with the left mouse button, or quickly moved to the center of the selection by using the right mouse button context menu and selecting <b>Center Rotation Pivot</b> or through <b>Tools->Center Rotation Pivot</b>, and then adjusted with the mouse.
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/5fca6be8-424f-4f70-9cf6-942f533d85a8" WIDTH="277" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>Note that the Pivot does not stay with the selection if you move it! It is defined universally for all selected objects, and needs to be moved each time you want to update it.  
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/16efc055-37ae-449d-a7ec-d54f51051215" VSPACE="0" HSPACE="0" BORDER="0">
<br><br><i>The result of rotating the model while using the Pivot.<br>Without it, it would rotate around the bounds center</i>.</P>