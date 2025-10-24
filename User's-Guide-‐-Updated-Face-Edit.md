`Source Level Editor 2.104`
<H4>Dialogue overview</H4>
<b>Face Edit</b> dialogue has been updated with new texture manipulation tools, texture Fit options, quick selection options, and one-click Nodraw assigning.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/8e85e911-edf0-41fc-843e-920d5b951246" VSPACE="0" HSPACE="0" BORDER="0">
<P STYLE="text-align : left;" ALIGN=LEFT>
<H4>Texture shifting</H4>
The <b>Rnd</b> buttons (<FONT COLOR="RED"><b>1</b></FONT>) for both X and Y directions allow for quick random offsetting, with the main intent being using it when texturing stairs and similar repeating elements.
<br>The <b>Shift step</b> options (<FONT COLOR="RED"><b>2</b></FONT>) control the increment of the texture offset on both X and Y which is particularly useful when dealing with tiled, trim-like, or grid-like textures.<br>Inputting a number here makes the Texture Shift controls go up and down by that amount of pixels; for example, inputting 32 in the upper Shift step field (for the X) then clicking the X Texture Shift arrows will make it go from 0 to 32, then 64, then 96 and so on.<br>Float values work as well. Zero prevents any texture shifting, except when using Justify buttons.
<H4>Texture shearing</H4>
The <b>Texture Shear</b> controls (<FONT COLOR="RED"><b>3</b></FONT>) are essentially a shortcut for setting the face's UV values directly.<br>These allow for leaning/distorting a texture along the indicated axis. Note that these are face-aligned rather than world-aligned, as in X is the face's left/right, Y is the face's top/down, and Z normally does not play a role. 
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/8183d1b0-c288-4577-a3cb-9dc95e903bce" VSPACE="0" HSPACE="0" BORDER="0">
<br><br><i>Example of a texture being skewed by using X shear = 0.3</i>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>For Texture Shear to work it needs to be <b>Enabled</b> (<FONT COLOR="RED"><b>4</b></FONT>). Doing so suppresses the Rotate control, as texture rotation is internally tied to the same controls as Texture Shearing.
<H4>New Justify - Fit options</H4>
The <b>Fit</b> button  (<FONT COLOR="RED"><b>5</b></FONT>) opens into a drop-down list with multiple fit/tiling options.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/60df2f19-8a75-4935-a65e-f6bd87eb2cb4" VSPACE="0" HSPACE="0" BORDER="0">
<br><br><i>Example of a texture being skewed by using X shear = 0.3</i>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>
<ul>
<li><b>Whole Face</b> scales the texture to fit the face's area. This is what <b>Fit</b> did in Hammer 4.1 and before.</li>
<li><b>Fit Width</b> scales the X value but doesn't affect the Y.</li>
<li><b>Fit Height</b> is the opposite.</li>
<li><b>Tile [x times]</b> makes the entire texture fit x amount of times on the face. Values <1 mean fitting half or quarter of the texture on the face.</li>
<li><b>Reset to Default</b> restores the texture scale to <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Options#game-configs-tab">the default option</a>.</li>
</ul>
<H4>Grow/Pick selection by Angle</H4>
The <b>Grow</b> button (<FONT COLOR="RED"><b>6</b></FONT>, marked as <b>+</b>) can be used for selecting faces adjacent to the current selection, if their normals (angle) lie within tolerance set by the angle control on the right.
<br>Growing works by looking up faces that share vertices with the current selection, and checking the angles.
<br>It can be used for 'flooding' streets or facades, selecting them progressively instead of manually clicking every face.
<br>Some limitations of it are:
<ul>
<li>Needs faces to share vertices - sometimes apparently 'adjacent' faces, such as a room's floor and the door frame's threshold, won't share any, and the selection will stop there;</li>
<li>The checking algorithm gets slower the more faces are selected;</li>
<li>Shrinking the selection back is currently not supported (the <b>-</b> button does nothing as of 2.104).
</ul>
<br>The <b>Pick by angle</b> checkbox (<FONT COLOR="RED"><b>7</b></FONT>) works as a local version of this method.<br>When checked, every click on a face will run a check for adjacent faces (again, using shared vertices and the angle threshold), and select <i>immediate</i> neighbours. That is, it will only select a face and its neighbours, but not the neighbours' neighbours.
</ul>
<H4>Quck Nodraw assigning</H4>
The <b>Nodraw</b> button (<FONT COLOR="RED"><b>8</b></FONT>) changes the currently selected face's texture to <u>tools\toolsnodraw</u>.