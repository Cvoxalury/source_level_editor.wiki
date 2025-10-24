`Source Level Editor 2.104`
<H4>Overview</H4>
Skybox Preview in Source Level Editor (SLE) can be separated into two modes: <b>2D Skybox Preview</b> and <b>3D Skybox Preview</b>.
<H4>2D Skybox</H4>
"2D" means rendering the six planes forming the skybox, with the appropriate texture on them, the same way the game does. It maintains the illusion of infinite parallax by moving together with the camera, appearing to be infinitely far from it. It cannot be selected or otherwise interacted with, save for changing the texture.
<br>The texture is taken out of the Worldspawn options. If it fails to load, the render defaults to using <u>sky_day01_01</u> from <i>Half-Life 2</i>.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/9e6c7446-2370-427f-b13e-bbbd41538730" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>The skybox is toggled by using the <b>Preview Skybox</b> toolbar button or using the default hotkey, <b>Y</b>. It is rendered in place of faces that have a material with <i>%compilesky</i> or <i>%compile2Dsky</i> parameters.<br>In turn, those faces become invisible and unselectable in 3D; however, if selected in 2D, or as part of a group or a visgroup, those faces/brushes will be visible.
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/58d2c22f-425d-4054-8c01-df8e58b5624b" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>2D Skybox rendered on HL2's d1_canals_01.</i></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>Note that enabling Skybox Preview also turns on <b>Fog Preview</b>.
<br>It takes fog settings from the env_fog_controller entity (if multiple are present, it will prioritise the one with the Master spawnflag).
<br>As of SLE 2.104, fog blending between two colours is not emulated.
<H4>3D Skybox</H4>
Renders the objects and geometry marked as 3D Skybox, with the scale of the <b>sky_camera</b> entity, and appropriate offset from the map's center.<br>Requires previwing skybox to work; as in, without drawing 2D Skybox (see above), the 3D Skybox won't be drawn either, so toggle it with the same toolbar button or the hotkey.  
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/698b5e27-208d-466a-b4ec-84b6b441e72e" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>The same spot as above, now rendering the 3D Skybox as well.</i></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>Note that when 3D Skybox is previewed, fog settings are taken from the sky_camera entity.
<br>As of SLE 2.104, the fog applies to the same map - the 3D Skybox objects are not fogged separately like they are in-game.
<H4>Marking selections as 3D Skybox</H4>
The process is very simple and is entirely controlled by the user.
<br>Select any objects around the sky_camera you wish to be previewed. Then either open the selection's context menu with the right mouse button and select <b>Mark as 3DSkybox</b>; or go to <b>View->Mark Selection as 3DSkybox.</b>
<br>The selection should now be drawing scaled up and offset in the 3D View; their 'true' position, however, remains where it was.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/899a111d-d906-46d3-a8ed-f073ceddeced" VSPACE="0" HSPACE="0" BORDER="0"> <IMG SRC="https://github.com/user-attachments/assets/5a292869-2703-4c64-bc8b-095c5c66ea73" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>Context menu (left) and View menu (right) with the relevant items highlighted.</i></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>To undo, simply do the same but chose <b>Unmark as 3D Skybox</b>.
<br>
<br>Note: the Vertex Edit tool has been updated to show the vertices at the scaled up/offset positions as well.
<br>Also note: the state of being marked as 3D Skybox is not saved in the map document. It will only persist until the document is closed. It is also not retained by copies of the selected objects; mark them again if you need to.
<br>
<br>Known issues: 
<ul>
<li>Select few models don't scale correctly in 3D Skybox. This includes the animated Citadel model in <u>d1_trainstation_06</u>.</li>
<li>Bounds of the 3D Skybox brushes and its models show without scaling in 2D Views. This is intended, however, some artifacting will be seen when selecting 3D Skybox brushes in 2D.</li>
<li>3D Skybox is subject to the max drawing distance limit, so it needs to be extended to see all of it. This can be done in the Options (see the <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Options#3d-views-tab">user's guide section on it</a>) or using the 3D Views hotkeys (<b>1</b> and <b>2</b> by default).
<li>The previewed objects may also not render when flying too far away from their 'real' position.</li>
<li>To use the context menu with the previewed (scaled up) objects, you need to right-click their 'real' position'.</li>
</ul>