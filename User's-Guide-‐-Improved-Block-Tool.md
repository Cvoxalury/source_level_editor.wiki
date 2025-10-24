`Source Level Editor 2.104`
<H4>Instant Preview of Primitives</H4>
Source Level Editor (SLE) allows for instant preview of Block Tool primitives before creating them. It renders the future primitives with a white wireframe in 3D View and wireframe + light grey filling in 2D Views.
<br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<br><br><IMG SRC="https://github.com/user-attachments/assets/e047ed37-fbec-467a-a9d6-2a134998e53c" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>Instant preview of a Cylinder.</i></P>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/451af277-ba18-4ef6-923d-2e6b4a18f1dc" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>Instant previews of an Arch.</i></P>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/24e38cea-e310-4308-8b06-bbdcfb89eaec" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>Instant previews of a Torus.</i></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>Note: as of SLE 2.104, it does not preview reorienting or stretching primitives on creation (if <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Options#2d-views-tab">either</a> of <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Options#general-tab">the settings</a> are chosen).</SPAN>
<H4>Extended Primitives Category</H4>
In addition to Primitives and Prefabs categories of created objects, Block Tool can now create <b>Extended Primitives</b> - a category of more complex polyhedrons that would otherwise require using more than one brush or time-consuming clipping or vertex editing.
<br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<br><IMG SRC="https://github.com/user-attachments/assets/5c5a5e8c-bd73-4cf9-8b7f-e275fb63fe7d" VSPACE="0" HSPACE="0" BORDER="0">
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>The new category currently includes five items:
<ul>
<li>Antiprism (a prism with bottom face rotated by 180 / [number of sides] relative to the top face);</li>
<li>Bipyramid (a pyramid mirrored along its bottom face);</li>
<li>Elongated bypiramid (a bipyramid with rectangular faces inserted between its top and bottom sections);</li>
<li>Gyroelongated bypiramid (an elongated bipyramid with its mid part triangulated and the bottom section rotated by 180 / [number of sides]);</li>
<li>Icosahedron.</li>
</ul>
<br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/1c26185e-f40c-4129-b92f-6c9e78b0eeb9" WIDTH="350" HEIGHT = "350" VSPACE="0" HSPACE="0" BORDER="0"> <IMG SRC="https://github.com/user-attachments/assets/ff3ecf7d-6fac-4a33-9887-62a6f36497c5" WIDTH="350" HEIGHT = "350" VSPACE="0" HSPACE="0" BORDER="0">
<br>
<IMG SRC="https://github.com/user-attachments/assets/90cecda2-add4-45d7-95bc-60eb8be29d95" WIDTH="350" HEIGHT = "350" VSPACE="0" HSPACE="0" BORDER="0"> <IMG SRC="https://github.com/user-attachments/assets/895d2588-7a8a-4b9b-b2cf-f82707645702" WIDTH="350" HEIGHT = "350" VSPACE="0" HSPACE="0" BORDER="0">
<br>
<IMG SRC="https://github.com/user-attachments/assets/114fe3ab-088f-4920-b21a-3a7eecdd2054" WIDTH="350" HEIGHT = "350" VSPACE="0" HSPACE="0" BORDER="0">
</P>
<br>
<br>
All of them are can be previewed before creation like the regular primitives.
<H4>Miscellaneous changes</H4>
<ul>
<li>Block Tool now has the <b>Start Angle</b> control.<br>It allows for rotating the primitive before the creation; previously it was only possible for Arches and Toruses.<br>As of 2.104 it does not rotate Wedges or Blocks.</li>
<li>Block Tool can now be 'nudged' (if nudging by arrow keys is <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Options#2d-views-tab">enabled in the settings</a>.</li>
<li>Block Tool can now be initiated (as in placing the creation box) in the 3D View, for faster building when using maximised 3D Viewport.</li>