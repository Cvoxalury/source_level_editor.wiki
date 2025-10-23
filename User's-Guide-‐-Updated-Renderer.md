`Source Level Editor 2.104`
<H4>Overview</H4>
Source Level Editor (SLE) introduces a number of changes to the render modes, material rendering, and aims to improve user convenience in relation to these areas.
<H4>Flat View changes</H4>
In Hammer 4.1, the Flat View renders solids in arbitrary colours and renders models the same way the Textured View does; displacements are rendered in pure white, making it difficult to work with them.<br>In SLE, all three render differently: the solids are grey, models are mono-colour/tinted based on their tris count, and displacements render with a wireframe.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/86360aee-c48f-48f7-bad9-6b9ab240a92b" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>Flat View of Lost Coast in Hammer 4.1.</i></P>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/19952906-d511-438a-a9e1-4f74f5723bdf" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>The same view in SLE.</i></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>The skybox is toggled by using the <b>Preview Skybox</b> toolbar button or using the default hotkey, <b>Y</b>. It is rendered in place of faces that have a material with <i>%compilesky</i> or <i>%compile2Dsky</i> parameters.<br>In turn, those faces become invisible and unselectable in 3D; however, if selected in 2D, or as part of a group or a visgroup, those faces/brushes will be visible.
<H4>More Preview Helpers</H4>
SLE adds several new visual helpers for accurately previewing entities: spotlights, ropes, and beams.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/8f9e058c-7b45-4ea1-bccb-9958c419fa8e" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>Previews of beams and spotlights.</i></P>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/ab1e5254-12aa-4ae5-92e9-77bdb292c0aa" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>Previews of textured ropes.</i></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>These helpers are somewhat experimental in 2.104, not fully emulating every aspect of in-game behavior. For example, beams don't simulate Noise and ropes don't preview Subdivision.
<H4>Hiding Tool Textures</H4>
SLE lets you effortlessly hide and unhide brushes covered with Tool Textures - triggers, areaportals, visclusters, clips, etc. As they tend to clutter the view and get in the way of selection, getting used to this function can go a long way toward making mapping easier and faster, without going into VisGroups to toggle Brush Entities and Tool Brushes (and more importantly, without affecting the compiled map in the process - they're only hidden in-editor).
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/1b7ea0cb-e4d0-47bf-9073-0c84e3daac31" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>The editor keeps a list of faces using textures from the <u>tools\</u> folder, minus Nodraw, Black and Skybox; rendering these faces can be toggled with the toolbar button <b>Show toolbrush faces</b> or the assigned hotkey (default: <b>T</b>).</SPAN>
<H4>Hiding Editor Objects</H4>
The same way tool brushes can be clutter, so can editor objects - entity icons, lines, model helpers. They too can now be hidden with a single button, <b>Show editor-only objects</b> or hotkey (default: <b>Shift+Y</b>).
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/89f989de-ab41-4bfd-8979-e38f470241e4" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>The full list considered 'editor-only' is as follows:
<ul>
<li>All node entities (info_node and related);</li>
<li>ai_*;</li>
<li>ambient_*;</li>
<li>assault_*;</li>
<li>color_*;</li>
<li>env_*;</li>
<li>filter_*;</li>
<li>game_*;</li>
<li>info_*;</li>
<li>ladder_*;</li>
<li>light*;</li>
<li>logic_*;</li>		
<li>math_*;</li>
<li>path_*;</li>	
<li>phys_*;</li>
<li>point_*;</li>
<li>scripted_*;</li>
<li>test_*;</li>
<li>vgui_*;</li>
</ul> 
<br>Like tool brushes, these are only hidden in-editor, not affecting compilation.
<H4>Skybox Preview</H4>
See <a href="[User's Guide - New Features - Skybox Preview.htm](https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Skybox-Preview)">Skybox Preview</a>.<br>
<H4>Material Proxies</H4>
SLE supports all standard Material Proxies and previews them in realtime, for effects like scrolling textures, Sine, animated textures. There is no setting that controls it; it's always on.<br>One known bug affects Shaded Textured View: in it, proxies often affect the wrong materials (such as a scrolling-texture force field causing nearby metal walls to also scroll), and sometimes causes the UV to stretch. Currently the only solution is to switch away from Shaded Textured View.