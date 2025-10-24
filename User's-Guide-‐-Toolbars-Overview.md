`Source Level Editor 2.104`
<H4>Overview</H4>
Source Level Editor (SLE) replaces the main toolbar (also known as <b>Map Operations</b> toolbar in Hammer 4.1) with an updated version.<br>The reason for it was twofold: removing several buttons and adding new ones required altering the graphics file, and while at it, it was decided to also enlarge it (from 32px to 40px in height) to make it easier to see.<br>As such, it was also re-styled.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/47b506c3-bdaa-4527-add5-bb01f44beb4f" WIDTH="1024" HEIGHT="32" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
For the sake of modularity and fitting on resolutions <= 1280x720, this toolbar is actually broken up into several individual bars. We'll go through them from left to right.
<H4>Undo/Redo</H4>
<IMG SRC="https://github.com/user-attachments/assets/6edfdf64-8fb3-45d4-940f-79ff037582e7" VSPACE="0" HSPACE="0" BORDER="0"></P>
<br>
Self-explanatory.
<H4>Grid, Selection, Rotation settings</H4>
<IMG SRC="https://github.com/user-attachments/assets/96f1f94b-8eac-4c54-aa9e-6fa95bec2b39" VSPACE="0" HSPACE="0" BORDER="0"></P>
<ol>
<li><b>Toggle grid</b> - toggles it in 2D Views</li>
<li><b>Smaller grid</b> - decreases Grid size</li>
<li><b>Larger grid</b> - increases Grid size</li>
<li><b>Toggle Select-by-handles</b> - controls whether objects in 2D can be selected by center x-shaped handle, or clicking anywhere on them</li>
<li><b>Toggle auto selection</b> - if pressed, drawing a selection rectangle in 2D and letting go of left mouse button will select objects within the rectangle. Otherwise, the user needs to press Enter to confirm selection.</li>
<li><code>(SLE)</code> <b>Toggle Rotation snap</b> - if pressed, rotation will be constrained to <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Options#2d-views-tab">the user-selected angle snap value</a>.</li>
<li><code>(SLE)</code> <b>Use Rotation Pivot</b> - toggles Rotation Pivot, which allows for rotating objects around a user-defined point in space rather than the object's bounds center point.</li>
</ol>
<H4>Grouping, Hiding, Cordons, Face Edit</H4>
<IMG SRC="https://github.com/user-attachments/assets/422b6b37-3270-4c76-a601-92d0f73d54e9" VSPACE="0" HSPACE="0" BORDER="0"></P>
<ol>
<li><b>Group selected objects</b> - self-explanatory.</li>
<li><b>Ungroup selected groups</b> - ditto.</li>
<li><b>Toggle group ignore</b> - switches Select mode between <b>Groups</b> and <b>Solids</b>.<br>Its hotkey (default: <b>I</b>), however, cycles through Groups, Objects and Solids.</li>
<br>
<li><b>New Visgroup</b> - opens the <b>Move To Visgroup dialogue</b>. Does nothing if the selecton is empty.</li>
<li><b>Hide unselected objects</b> - ditto, but using unselected objects.</li>
<li><b>QuickHide</b> - hides the selected objects without putting them in a visgroup; persists until the map document is closed or the objects are unhidden.<br>Saving the map document while some objects are hidden makes them not appear in the compile.</li>
<li><b>QuickHide Unselected</b> - ditto, but using unselected objects.</li>
<li><b>Restore Hidden</b> - unhides objects hidden by either of the previous two commands.</li>
<br>
<li><code>(SLE)</code> <b>Toggle Cordon State</b> - toggles on/off state of all active cordons. Unlike in Hammer 4.1, this button is only active if there's at least one cordon present. It does not initiate the creation of a new cordon otherwise.</li>
<li><b>Edit Cordon Bounds</b> - turns on the cordon editing mode, in which blue resize handles are active.<br>To disable, switch to Select Tool.</li>
<li><code>(SLE)</code> <b>New Cordon</b> - prompts the user for new cordon name, then adds it to the list of cordons (the third tab of the Visgroups toolbar).<br>Enables the cordon editing mode after making a new cordon.</li>
<li><b>Radius Culling</b> - toggles Radius Culling. Unlike Hammer 4.1, there's no hotkey associated with it, and it resets to Off when closing the map document.</li>
<li><b>Texture Lock</b> - toggles Texture Lock, when textures stay "attached" to faces when moving or reshaping their solids.</li>
<li><b>Texture Scale Lock</b> - toggles Texture Scale Lock, when resizing solids aut-adjusts texture scale for each face.</li>
<li><b>Toggle Face Alignment</b> - toggles between Face and World alignment on newly created brush faces.</li>
<li><code>(SLE)</code> <b>Displacement vertex lock</b> - when pressed, using Raise/Lower mode in the Displacement Tool makes the sculpt handle "lock onto" the target vertex until the user lets go of the left mouse button.<br>Same can be achieved by holding down Shift while sculpting in Raise/Lower mode.</li>
</ol>
<H4>Visibility</H4>
<IMG SRC="https://github.com/user-attachments/assets/c6861906-3d31-4051-931f-fe998d97208e" VSPACE="0" HSPACE="0" BORDER="0"></P>
<ol>
<li><b>Hide non-disp sides of disp brushes</b> - if pressed, brushes that had any sides turned into displacements will only show those sides; others will be invisible and unselectable.<br>Otherwise the brush will render as a mixture of displacement/'plain' faces and those can also be selected.<br>This button is named "Disp Mask Solid" in Hammer 4.1.</li>
<li><b>Disp Draw 3D</b> - if unpressed, displacement will render same as flat faces in 3D Views.</li>
<li><b>Toggle helpers</b> - helpers are preview elements such as light cones, radius wireframe spheres, new point_spotlight and env_beam previews.</li>
<br>
<li><b>Toggle models in 2D</b> - if pressed, unselected model entities will render in wireframe in 2D, unless zoomed out far enough. Otherwise they will render as their bound boxes.<br>Selected entities will render as translucent textured models either way.<br>This also controls rendering of displacement wireframe in 2D, although it is unrelated to models.</li>
<li><b>Toggle model fade preview</b> - if pressed, moving away from model entities will cause them to fade out in 3D.<br>The fade-out is tied to <i>fademindist</i> and <i>fademaxdist</i> values. If at default values (-1 and 0, respectively), no fade-out will occur.</li>
<li><b>Display collision meshes</b> - toggles rendering of collision mesh wireframe.<br>In 2D, that wireframe will also replace the regular mesh wireframe.<br>In 2D, it is also susceptible to <b>Toggle models in 2D</b> check.<br>In SLE, the colour of the wireframe <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Options#colors-tab">can be set in the Options->Colors tab</a>.</li>
<li><b>Display detail props on terrain</b> - toggles rendering of detail props (grass sprites) in 3D.<br>They will only render on displacement surfaces, even though they can be emitted in-game on 'plain' brush surfaces.<br>They will render within the <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Options#3d-views-tab">the Detail render distance set in Options->3D Views</a>.</li>
<li><b>Show nodraw faces</b> - toggles rendering of brush faces with materials that have <i>%compilenodraw 1</i> VMT parameter.<br>In Hammer 4.1, it is hardcoded to only filter <u>tools\toolsnodraw.vmt</u>. In SLE, it checks for the VMT parameter, and as such, can make some other materials not draw, such as stock <u>tools\toolsplayerclip.vmt</u></li>
<li><code>(SLE)</code> <b>Show toolbrush faces</b> - similar to above, but filters any materials in the <u>tools\</u> folder, <i>except</i> <u>toolsnodraw.vmt</u>, <u>toolsblack.vmt</u>, <u>toolswhite.vmt</u>, and materials with <i>%compilesky</i> or <i>%compile2Dsky</i> parameters</u>.<br>Useful for hiding from view triggers, areaportals, clips; does not affect compilation.<br>Works with custom materials too.</li>
<li><code>(SLE)</code> <b>Show editor-only objects</b> - toggles visibility of a number of entities matching hardcoded wildcarded sets.<br>Among them are ai_*, env_*, info_*, logic_*, path_*, point_*, script*, and others, as well as nodes and lights.<br>Useful for de-cluttering the view when not working on entities; does not affect compilation.</li>
<li><code>(SLE)</code> <b>Preview Skybox</b> - hides from view skybox faces while rendering the skybox around the world using the same algorithm the engine uses, based on the Worldspawn sky name setting.</li>
</ol>
<H4>Check Problems and Run Map</H4>
<IMG SRC="https://github.com/user-attachments/assets/635cec33-6a2d-4cad-ba11-109ebfdc76c0" VSPACE="0" HSPACE="0" BORDER="0"></P>
<ol>
<li><b>Check map for problems</b> - opens the related dialogue.</li>
<li><b>Run Map!</b> - opens the Run Map (compile) dialogue.</li>
</ol>
<H4>Moving, hiding, and restoring toolbars</H4>
<br>Every toolbar is modular and can be dragged by the thin frame around the buttons with the left mouse key to align, reorient, undock, or hide them.
<br>Dragging a toolbar onto the document frame (where the viewports are) undocks them, after which the frame with a close button will appear.
<br>Dragging them onto the main frame and letting go docks them again.
<br>Any closed toolbars can be re-opened via <b>View->Screen Elements->[name of the bar].