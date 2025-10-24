`Source Level Editor 2.104`
<H4>Dialogue overview</H4>
Object Properties dialogue (OP) has been updated with several new controls, cosmetic bugfixes, and expanded functions.
<H4>Class info tab</H4>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/3fc1058c-cc3b-46a9-b36e-e825389d8b13" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0">
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>
<br>The <b>Wiki</b> button (<FONT COLOR="RED"><b>1</b></FONT>) opens a URL on Valve Developer Community (VDC) by passing the class name as part of the address. In other words, if a page about the selected entity exists on VDC, it will open that page.
<br>The <b>Quick Access</b> button (<FONT COLOR="RED"><b>2</b></FONT>) opens into a drop-down list of suggested classes to quickly change the selection into. These classes are chosen in the Options (see <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Options#game-configs-tab"> the user's guide section</a>).
<br>The <b>Random Yaw</b> button (<FONT COLOR="RED"><b>3</b></FONT>, partially obscured) sets the yaw (rotation around the Z axis) to an arbitrary value from 0 to 360. This is useful when putting down clusters of props and not wanting them to look too repepetive.
<H4>Outputs tab</H4>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/9ccedc1e-6406-4c6d-8016-c3450224a720" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0">
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>
<br>The Fire Once checkbox has been replaced with <b>Times to Fire</b> control (<FONT COLOR="RED"><b>1</b></FONT>). Outputs can be made to fire a chosen number of times before being removed from the entity (this is tracked by the game's code).<br>This system always existed in Source, and "Fire Once" simply meant using "1" as the limit, and "-1" as firing unlimited amount. As such, this change retroactively works with any game, not requiring game code changes.
<br>The second <b>Mark</b> button (<FONT COLOR="RED"><b>2</b></FONT>) can be used for marking (selecting) entities passed as an argument for output parameter override.<br>For example, the output SetParent expects a name of the parent entity as the argument. The <b>Mark</b> button can locate that entity in the map, making checking outputs easier.
<H4>Model tab</H4>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/66b6c58b-9c5f-4191-b853-eb909dd932af" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0">
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>
<br>The biggest difference is seen in the revamped Model tab.
<br>The <b>Frame</b> slider (<FONT COLOR="RED"><b>1</b></FONT>), previously non-functional, now can scroll through the model's animation length (the span is treated as 0-1 rather than frame-based like in HLMV).
<br>The <b>Play Animation</b> checkbox (<FONT COLOR="RED"><b>2</b></FONT>) toggles realtime playback of animations.
<br>The <b>Activity</b> readout (<FONT COLOR="RED"><b>3</b></FONT>) prints the name of the Activity associated with the sequence, similar to HLMV.
<br>The <b>Model data</b> box (<FONT COLOR="RED"><b>4</b></FONT>) contains several readouts printing technical information: the full model path, internal version, triangle count, physical mass, and the surfaceprop.