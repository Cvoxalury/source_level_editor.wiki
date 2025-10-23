# Source Level Editor 2.104 FAQ

<H2>Frequently Asked Questions</H2>
<b>What is Source Level Editor?</b>
<br>Source Level Editor (SLE) is a custom edited version of Hammer 4.1. It is not meant to be a radical overhaul of Hammer, rather, it iterates and adds polish to the basic workflow to make mapping experience smoother, more consistent, expanded and, in some areas, automated.<br>Development of SLE started in November 10, 2020.
<br>
<br>
<b>What are SLE's highlights?</b>
<br>SLE's main areas of improvements are brush & entity workflow, working with displacements and textures, and revisions of user interface (UI).
<br>
Tool improvements:
<ul>
<li>All Block Tool primities are previewed before creation, including preview of arches and toruses;</li>
<li>3-Point clipping is added, allowing for freeform clipping at any angle;</li>
<li>Face Edit Tool supports growing selection by angle and texture skewing (a.k.a. shearing);</li>
<li>Displacement Tool supports free dragging of vertices, 45° angle XY sculpting axis, fixed Face Normal axis;</li>
<li>Vertex Edit Tool supports XYZ transform for vertices and collapsing edges with the Delete key;</li>
<li>Material Browser includes Favourites materials list specified per-game;</li>
<li>Sound Browser now supports parsing soundscapes for selecting them;</li>
<li>Model Browser now displays attachments and can filter out Only Used models;</li>
</ul>
Render improvements:
<ul>
<li>SLE can display both regular skybox and 3D Skybox;</li>
<li>Material Proxies work in 3D View;</li>
<li>Several visual entities have previews, such as beams and spotlights;</li>
<li>Rendering of Tool Textures and Editor Objects is toggleable;</li>
</ul>
UI improvements:
<ul>
<li>Hotkeys are now defined in an external, user-editable file and can be reassigned for every supported command;</li>
<li>Customisable 2D and 3D colours (such as grid lines, the void, selected objects, instances) can be configured in the Options;</li>
<li>Run Map Dialogue (non-Expert) has been expanded with common compile options;
<li>Numerous tool and config dialogues have been cleaned up and/or expanded;</li>
</ul>
Stability improvements:
<ul>
<li>Multiple crash bugs, performance slowdowns and limits from the original Hammer have been dealt with.</li>
</ul>
The full spreadsheet of features and changes can be found on Google Sheets: <a href="https://docs.google.com/spreadsheets/d/1uqCHjbjhXvRDr77jTaQFajo1EvFPy297ZsINmf5sF90">link</a>.
<br>
<br>
<b>What games does SLE support?</b>
<br>Fully supported games are:
<ul>
<li><i>Half-Life 2</i> and its Episodes;</li>
<li><i>Half-Life 2: Deathmatch</i>;</li>
<li><i>Source SDK Base 2013</i> games and mods;</li>
<li><i>Portal</i>;</li>
<li><i>Team Fortress 2</i>;</li>
<li><i>Day of Defeat: Source</i>;</li>
<li><i>Counter-Strike: Source</i>.</li>
</ul>
Essentially, as SLE is built off of 2013 branch of Hammer 4.1, all Source 2013 games should be supported.<br><br>Games with untested/likely very limited support (or lack of any support) include:
<ul>
<li><i>Garry's Mod;</i></li>
<li><i>Alien Swarm;</i></li>
<li><i>Left 4 Dead 1&2;</i></li>
<li>Games on older Source branches.</li>
</ul>
Unsupported games include <i>Portal 2</i>, <i>CS:GO</i> and anything newer.
<br>
<br>  
<b>What are SLE's minimum system requirements?</b>
<br>The min reqs it's been tested on are Windows XP 32bit, Pentium 4 3.00 GHz, 3GB RAM, 512MB VRAM, and 1024x768 screen resolution.<br>Not all UI elements may fit fully/comfortably by default on 1024x768, requiring user adjustment.