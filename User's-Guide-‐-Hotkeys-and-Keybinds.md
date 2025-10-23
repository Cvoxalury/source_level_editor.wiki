<H2>Source Level Editor 2.104 Hotkeys and Keybinds</H2>
<b>Overview</b>
<br>
<br>Source Level Editor (SLE) adds numerous new hotkeys and keybinds while also reassigning and removing some from Hammer 4.1.<br>On top of that, <u>nearly all hotkeys and keybinds can now be edited by the user instead of being hard-coded</u>.<br>Below are all hotkeys used by default in SLE. The table does not include removed hotkeys from Hammer 4.1.
<br>
<br>
<b>List of new or replaced hotkeys/keybinds</b>
<br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<br>
<IMG SRC="https://github.com/user-attachments/assets/76f2bd9f-b29a-4bbb-86bc-c6b51dbff640" WIDTH="576" HEIGHT="1430" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<br>
<b>Editing hotkeys and keybinds</b>
<br>
<br>Hotkeys and keybinds are now loaded from an external file:
<ul><li><u>[editor location]\level_editor\cfg\level_editor_keybinds_default.cfg</u></li></ul>
<br>At the moment, there is no in-editor tab to edit the keybinds. The user needs to do it manually by editing the keybinds file.
<br>You can edit <u>level_editor_keybinds_defult.cfg</u> directly, but it is advised to keep a separate file:
<ol>
<li>Copy <u>level_editor_keybinds_defult.cfg</u> to the same directory where it is found.</li>
<li>Rename it to <u>level_editor_keybinds.cfg</u>.</li>
<li>Now commence editing. This file will take priority over the 'default' one.</li>
</ol>
<br>The keybinds file itself is commented: each block describes the bound command.
<br>Swapping the hotkey is as easy as replacing its letter with a desired one, for example:
<ul>
<li>The <b>Select All</b> hotkey in SLE is <b>Ctrl+A</b> (as is the standard in most software);<br>and <b>Autosize 4 Views</b> is <b>Ctrl+Shift+A</b>.</li>
<li>In Hammer 4.1, Autosize Windows is Ctrl+A while Select All is not bound.</li>
<li>To change the bind back to the original, find <FONT COLOR="NAVY"><b>ID_VIEW_AUTOSIZE4</b></FONT> in the keybinds file.<br>You will see it has the "A" key specified, and 'modifiers' <b>ctrl 1</b> and <b>shift 1</b>.<br>Change the latter to <b>shift 0</b> or simply remove the line.<br>Now <b>Ctrl+A</b> will work as the hotkey for this command; but you still need to change "Select All" so there's no conflict.</li>
<li>Find <FONT COLOR="NAVY"><b>ID_EDIT_SELECTALL</b></FONT> in the keybinds file.<br>You can either change its hotkey by changing the letter and/or adding <b>shift 1</b> and/or <b>alt 1</b>, or remove the bind by commenting out the block, by placing <b>//</b> before all of its lines (an example of this can be seen at the very top of the file).
</ul>
<br>After you're editing, you'll need to restart SLE to apply new keybinds.
<br>
<b>Note</b>: some keys use shorthands or 'technical' names. For example, to bind Page Up and Page Down, use "PgUp" and "PgDn", respectively. To bind arrow keys, use "VK_UP", "VK_DOWN", "VK_RIGHT", "VK_LEFT".
<br>