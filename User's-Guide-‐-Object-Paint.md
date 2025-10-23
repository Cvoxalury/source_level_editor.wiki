`Source Level Editor 2.104`
<H4>Tool Overview</H4>
<b>Object Paint</b> is a new tool in Source Level Editor (SLE), derived from the 'Sprinkle Tool' from the 2015 Hammer (i. e. <i>CS:GO</i> Hammer).
<br>Its main application lies in quickly populating terrain with clusters of props taken from user-defined presets.<br>Its secondary application can be seen in quickly placing specific entities with specific settings while snapping them to the grid.
<H4>Scripting the tool</H4>
Object Paint is a script-based tool. All of its settings are loaded from a file <u>scripts\editor\object_paint_test.txt</u> which needs to be placed in your game/mod. A sample file is provided with SLE, found in <u>[editor install location]\level_editor\cfg\</u>. 
<br>Here's an example of formatting a data block for the tool:
<br><br>
<P STYLE="text-align : left;" ALIGN=LEFT>
<IMG SRC="https://github.com/user-attachments/assets/9e8f6ad0-3a63-43de-bdf3-0775a2049962" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br><ol>
<li><b>"Bramble and shrub (static")</b> is what shows in the tool's type list. Give this a descriptive enough name;</li>
<li><b>base</b> block defines the class of the entity (<b>classname</b>; there can only be one per type) and the default spacing (<b>grid [X] [Y]</b>);<br>you can also specify <b>z_offset [integer]</b> to automatically raise the entities along the Z axis, if their origin lies above the 'root' of the model;</li>
<li>the number-based blocks, in this case <b>20, 8 and 1</b>, refer to the probability of placement of each object variation. The highest 'wins' over lower ones;</li>
<li>the contents of each number-based block contains the keyvalues, same as you'd see in Object Properties with the 'Smart' editing off; in the sample's case, the shrubs are given non-solid collision, disabled vertex lighting (as they're not large enough to benefit from it), and predefined fade distances adequate for the props their size.</li>
</ol>
<H4>Using the tool</H4>
Switch to the tool by pressing the Tools sidebar button with a flower (between Block Tool and Face Edit Tool) or using the hotkey (default: <b>Ctrl+Alt+S</b>). This will open its dialogue.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/8f582237-857d-4afc-9bac-0e765f003191" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<ol>
<li><b>Type:</b> this drop-down list is populated from the script file, <u>scripts\editor\object_paint_test.txt</u>;</li>
<li><b>Mode:</b> there are four modes:
<ol>
<li><i>Additive</i> simply places the entities continuously. Use this sparingly, lest you may quickly run into performance hit, slow down the editor, or even crash it;</li>
<li><i>Subtractive</i> works similarly to an eraser, removing objects within the tool's radius that match the base's classname. <b>Use this with caution</b> as it only checks the classname - you man inadvertently remove already-placed entities like prop_statics;</li>
<li><i>Replace</i> places new entities but does not let them 'accumulate' like <i>Additive</i> does; if their position matches they will be replaced, keeping the total count limited. <b>Like <i>Replace</i>, this may unintentionally replace other entities</b>;</li>
<li><i>Overwrite</i> looks for already-placed entities in the tool's radius and swaps them with new ones; this mode can only replace entities placed with the tool.</li>
</ol></li>
<li><b>Density:</b> works as a probability check for whether an entity will be placed on each grid position. 100% means it will always be placed;</li>
<li><b>Grid Size:</b> the spacing values override;</li>
<li><b>Use Grid:</b> updates the above values with the current grid size;</li>
<li><b>Use Grid Size from Definition:</b> if checked, the script file will define the spacing; otherwise the current grid size will;</li>
<li><b>Random Yaw:</b> if checked, placed entities will be randomly rotated around the Z axis;</li>
<li><b>Align Objects On Surface:</b> if checked, the entities will be placed perpendicular to the terrain; does not work if <b>Random Yaw</b> is on.</li>
</ol>
<br>Note: holding <b>Ctrl</b> while using Object Paint will work as an eraser, removing the placed objects (and only them).
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/f8437822-ec88-461e-986e-9a20dce9f96b" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>The tool's handle, dialogue, and placed entities.</P>
<P STYLE="text-align : left;" ALIGN=LEFT>