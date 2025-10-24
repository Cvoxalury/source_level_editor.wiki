`Source Level Editor 2.104`
<H4>Overview</H4>
<b>Multiple Cordons</b> are a feature backported from 2015 Hammer, i. e. the <i>CS:GO</i> Hammer. Whereas Hammer 4.1 allowed for adding and saving a single unnamed cordon. Source Level Editor (SLE) lets the user create independent toggleable cordons, name them, merge them, view and manage their state in a tab next to the VisGroup tabs.
<br>
<br>Note: as this implementation is derived from the official one, it should be compatible with other custom forks of Hammer that add this feature.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/f86301f5-4e81-474a-96e4-2a66134e1de2" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>d1_trainstation_05 without any cordons.</i></P>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/24a15dc7-5778-409b-a3b5-82c3f5b87fb7" WIDTH="600" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>The same map with three cordons (see below) enabled.</i></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<H4>Using the tool</H4>
The two main changes in regards to using the Cordon is a new VisGroups bar tab, <b>Cordons</b>, and a new toolbar button, <b>New cordon</b>.  
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/066057ce-8cb5-4d57-9ce3-dc08541cfb7f" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>The tab listing active cordons added in d1_trainstation_05.</i></P>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/bac054d6-cbf9-4b03-9ead-0563c0ed7739" VSPACE="0" HSPACE="0" BORDER="0">
<br><i>The toolbar with the three cordon buttons: Toggle cordon state, Edit cordon bounds, New cordon.</i></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>As described in the <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Toolbars-Overview">guide's section on the toolbars</a>, <b>Toggle cordon state</b> and <b>Edit cordon bounds</b> need at least one cordon to work; <b>New cordon</b> adds a cordon (and prompts the user to name it).
<br>When the new cordon gets added, it enables the bounds editing mode. After adjusting the cordon, exit the mode by switching to the Selection Tool.
<br>To edit an existing cordon again, select it with left-click (on either the cordon or the 'box' sub-element) in the tab, then press the toolbar button.
<br>
<br>Pressing the checkbox next to the cordon toggles its state; 'disabled' cordons are hidden together with their contents.
<br>Pressing <b>Mark</b> under the Cordon tab selects all objects withing that cordon's bounds.
<br>Dragging a cordon onto another in the tab with the left mouse button will prompt you about merging them. Merged cordons keep their boxes, which can be edited separately.
<br>
<br>Note: when loading an older VMF with a single cordon - that is, one saved in Hammer 4.1 - SLE will re-save that cordon as the first active cordon in the 'new' format.