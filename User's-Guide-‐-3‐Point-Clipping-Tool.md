<H2>Source Level Editor 2.104 Features: 3-Point Clipping</H2>
<b>Tool overview</b></FONT>
<br>
<br>Source Level Editor (SLE) adds a new version of the Clipping Tool - the <b>3-Point Clipping Tool</b>. The regular version uses 2 points and a view axis to build a clipping plane, ensuring it is always perpendicular to the active view; the new version uses 3 points to build a plane at any arbitrary angle, allowing for easy, quick slicing and chiseling of brushes in both 3D and 2D Views.<br>SLE also updates the regular verson in a couple ways; more on that at the bottom.
<br>
<br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/423da354-03e1-4939-adef-9acced80c49f" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
  
<b>Using the tool</b></FONT>
<br>
The new clipper also works by setting up points in a viewport, adjusting if necessary, and confirming clipping by pressing <b>Enter</b> (or opening the context menu with the right mouse button).<br>The difference is it has 3 plane points, each coloured to help differentiate them, especially when working in both 3D and 2D viewports.<br>At first, one of the points is always "hidden" under another in 2D, because they will be placed at first along the "depth" axis of that viewport. However they can be dragged from "under" another handle, after which it is easy to move all 3 coloured handles in the viewports.
<br>
<br><IMG SRC="https://github.com/user-attachments/assets/0f2e90b1-14d7-455c-a961-d93bd5d8856c" WIDTH="250" HEIGHT="250" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>Only 2 out of 3 handles are visible...</i>
<br><br><IMG SRC="https://github.com/user-attachments/assets/110775eb-53f0-4fe4-82ea-ec0f9b451144" WIDTH="250" HEIGHT="250" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>The third one simply needs to be dragged from "under" another.</i></P>
<b>Regular Clipping Tool updates</b>
<br>
The regular clipper now reports the clipping plane relative angle. The perceived horizontal (of the viewport) is 0 degrees, and vertical is 90; all angles are shown within this span, as in, moving the plane so it faces the "opposite" does not make it report the angle as a negative or going over 90.
<br>
<br><IMG SRC="https://github.com/user-attachments/assets/e8ce6db9-0b94-4053-a5b3-4a03898a96ba" WIDTH="250" HEIGHT="250" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>A vertical plane counts as 90 degrees.</i>
<br><br><IMG SRC="https://github.com/user-attachments/assets/6f1797b4-30ba-4010-99c5-1fad2a73c0c9" WIDTH="250" HEIGHT="250" VSPACE="0" HSPACE="0" BORDER="0"> <IMG SRC="https://github.com/user-attachments/assets/886ac2ad-6c43-47df-a75c-cf47632b2cb5" WIDTH="250" HEIGHT="250" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>Both these planes count as ~30 degrees.</i></P>
<br>
<br>
The clipping plane handles can now be placed and moved in the 3D viewport.<br>In the case of the 3-Point Clipper, this is arguably its main mode as it means simply clicking three times to form a plane, then confirming the operation - very straightforward.<br>With the regular clipper, it may be a little more odd at first, as the clipping plane may be placed counterintuitively or it may require placing <i>and</i> moving the handles before it is visible.<br><br>Moving the handles works the same way as moving selected objects or vertices in the Vertex Edit - just drag them with the left mouse button.