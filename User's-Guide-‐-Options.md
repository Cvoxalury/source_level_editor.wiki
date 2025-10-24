`Source Level Editor 2.104`
<H4>Overview</H4>
Source Level Editor (SLE) introduces several new Options and one new Options tab. This section will describe both old and new options; old ones - unchanged from Hammer 4.1 - will be given a brief overview while new ones will be explained in more depth.<br>
<H4>Game Configs tab</H4>
This section deals with game-specific settings kept in <u>GameConfig.txt</u>. Setting them up is a necessary step in <a href="https://github.com/Cvoxalury/source_level_editor/wiki/Setup-Guide">setting up SLE</a>.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/92d81320-af99-4799-bc75-7acf87722790" WIDTH="574" HEIGHT="732" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<ol>
<li><b>Configuration:</b> this drop-down list selects the game config for which the settings will be saved.
<br><code>(SLE)</code> The <b>Rename</b> button allows for renaming of a highlighted config;
<br><code>(SLE)</code> The <b>Open Configs Folder...</b> button brings the user to <u>GameConfig.txt</u>.
</li>  
<li><b>Game Data files:</b> the list of loaded FGD files, same as Hammer 4.1.<br><code>(SLE)</code> <b>Edit</b> now opens the highlighted FGD in the preferred text editor rather than always using Microsoft Notepad.</li>
<li><b>Texture Format:</b> selects the texture format; the only option at the moment is the Source-compatible VMT materials.</li>
<li><b>Map Format:</b> selects the format in which maps are saved and loaded.
<br><i>Half-Life 2</i> is the standard across its namesake, <i>Source SDK Base</i> and most games. Files are saved and loaded as VMFs.
<br><i>Half-Life:</i> saves and loads RMFs files. Experimental support level.
<br><code>(SLE)</code> <i>Team Fortress 2</i>: also uses VMFs, except for using unprintable character instead of commas when saving entity outputs. Necessary to load <i>TF2</i> levels. Incompatible with <i>HL2</i> and everything that would use the first format.</li>
<li><b>Default Point Entity class:</b> when first starting with the Entity Tool, this entity will be the first in the list.</li>
<li><b>Default Solid Entity class:</b> when turning a brush into a solid entity, this will be the default suggested entity.</li>
<li><code>(SLE)</code> <b>Entity Class Quick Access 1-4:</b> these four classes will be available for quick assignment in Object Properties under the <b>Quick Access - Click to expand...</b> button.<br>Assign them to something you use often to quickly change new entities to it, rather than scrolling through the class list.</li>
<li><b>Default texture scale:</b> newly created brushes' faces will have this texture scale.<br><code>(SLE)</code> VMTs with <i>%defaultscale</i> [float] parameter can override this.</li>
<li><b>Default lightmap scale:</b> same as above, but for lightmap scale (no VMT-based override).</li>
<li><b>Cordon texture:</b> when using the Cordon Tool, cordons are turned into brushes on compile. This texture will be assigned to them.</li>
<li><b>Game Executable Directory:</b> the path to the base game.</li>
<li><b>Game Directory:</b> the path to the mod folder.</li>
<li><b>Map Sources (VMF) directory:</b> where to store uncompiled VMF projects.</li>
</ol>
<code>(SLE)</code> In SLE, all file/folder browsers were replaced with full-style browser instead of the old tree-based one.

<H4>General tab</H4>
This section deals with settings shared between games.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/915979c8-9cb3-458d-928e-2122d4d1b98b" WIDTH="574" HEIGHT="732" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<ol>
<li><b>Use independent window configurations</b>: if unchecked, a new document will be created with the default 4-panes view (3D, 2D XY, 2D XZ, 2D YZ). Otherwise a single 2D XY pane will be created.<br>It is recommended to leave this unchecked.</li>
<li><b>Load default window positions with maps</b>: only applicable if the previous setting is checked.</li>
<li><b>Enable autosave</b>: self-explanatory.<br>Autosaves are given a special <u>vmf_autosave</u> file extension.</li>
<li><b>Time Between Saves:</b> self-explanatory.<br>In SLE, the default is lowered from 15 to 5.</li>
<li><b>Amount of hard drive space used for autosaves:</b> self-explanatory.<br>In SLE, the default is raised from 100 to 500 megabytes.</li>
<li><b>Number of map iterations to save:</b> the autosave files will have an increment value appended to them, such as 001, 002. After the limit set by this setting is reached, the oldest file will be replaced.</li>
<li><b>Autosave Directory</b>: self-explanatory. In SLE, the default directory is placed in the editor's subfolder:<br><u>[editor location]\level_editor\autosave\</u>.
<li><b>Undo levels:</b> self-explanatory.<br>In SLE, the default is raised from 50 to 100.</li>
<li><b>Max Cameras:</b> related to the Camera Tool.</li>
<li><code>(SLE)</code> <b>Prompt when deselecting more than N faces:</b> When using Face Edit Tool and having this many or more faces selected, the editor will warn the user if their next action (such as switching tools or clicking on a new face without multi-select) will cause them to lose the current selection.</li>
<li><b>Allow grouping and ungrouping while Ignore Groups is checked:</b> if checked, objects and solids can be grouped or ungrouped at any time. If unchecked, the user needs to switch to Objects or Groups Selection level before using grouping/ungrouping.</li>
<li><b>Stretch arches and toruses to fit original bounding rectagnle:</b> if checked, when using Arch Tool or Torus Tool, upon creation, the new solids will be stretched to match the tool's bounding box; this affects arches and toruses that aren't 'enclosed' i. e. have an arc of <360 deg.<br>In Hammer 4.1, a bug causes the stretched arches/toruses to also be offset by half of the box's size. This has been fixed in SLE.<br><code>(SLE)</code> In SLE, this setting checkbox is replicated in the Arch/Torus Tool dialogues so it can be toggled without going into Options.</li>
<li><b>Use VGUI model browser:</b> if checked, a newer model browser with previews will be used. If unchecked, a simpler folder browser (limited to the game's folder) with JPEG previews (if they exist) will be used.</li>
<li><code>(SLE)</code> <b>Show map restore prompt after improper program termination:</b> if checked, launching SLE after a crash or shutting down its process, SLE will prompt the user about opening the last worked on map.<br>This is the default behavior in Hammer 4.1. SLE adds an option to disable the prompt.</li>
<li><code>(SLE)</code> <b>Enable special splash screens:</b> if checked, the launch splash screen will occasionally change.
</ol>

<H4>2D Views tab</H4>
This section deals with 2D Viewport settings shared between games.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/e84fd35a-eb9b-4182-9c10-924cec142746" WIDTH="574" HEIGHT="732" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<ol>
<li><b>Display scrollbars:</b> controls the 2D panes' scrollbars for moving their view without using panning or zooming.<br>In SLE, this is disabled by default to slightly increase work area.</li>
<li><b>Draw Brush Vertices:</b> when checked, all brushes will render in 2D with small dots showing their vertices.<br>This does not affect the Vertex Edit Tool.</li>
<li><b>Draw Models:</b> when checked, unselected model entities will render in wireframe in 2D, unless zoomed out far enough. Otherwise they will render as their bound boxes. Selected entities will render as translucent textured models either way.</li>
<li><b>White-on-Black color scheme:</b> when checked, the default 2D background will be dark (graphite) with light grey lines. Otherwise, the background will be close to white, with dark grid lines.<br><code>(SLE)</code> In SLE, if using custom colours (see <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Options#colors-tab">the guide section on Color options</a>), the colours won't change when switching this setting.</li>
<li><b>Use Visgroup colors for object lines:</b> if checked, objects will render with their assigned Visgroup's colours in 2D.<br>Appears to be not reliable.</li>
<li><b>Keep visgroup when clone-dragging:</b> if checked, objects created via cloning (holding Shift and moving an object to create its clone) will keep the original's visgroup data in the clone.</li>
<li><b>Arrow keys nudge selected object/vertex:</b> if checked and using Select Tool, pressing arrow keys will move selected objects while snapping to grid (holding Ctrl disables the snap; objects are nudged by 1 unit).<br>If using Vertex Edit Tool, the keys nudge vertices.<br>In SLE, Block Tool creation box is also nudged.<br>If not checked, arrow keys turn the camera in 3D and pan the 2D views.</li>
<li><b>Reorient primitives on creation in the active 2D view:</b> if checked, creating solids with Block Tool rotates them so their top faces the currently active (last hovered over by the mouse or clicked on) 2D View.</li>
<li><b>Automatic infinite selection in 2D windows (no ENTER):</b> if checked, drawing a selection area in 2D instantly selects brushes and entities within the area. Otherwise the user needs to confirm selection by pressing Enter.</li>
<li><b>Select objects by center handles only:</b> if checked, the x-shaped pointer in the middle of brushes and bounding boxes needs to be clicked to select an object. Otherwise, clicking anywhere on it is enough.</li>
<li><b>Center on camera after movement in 3D:</b> if checked, when using Camera Tool and having an active camera, 2D Views will center on it after done moving in the 3D view.</li>
<li><code>(SLE)</code> <b>Snap rotation angle:</b> replaces Hammer's 4.1 checkbox <b>Default to 15 degree rotation</b>. Now the snap angle can be selected from the drop-down list.<br><code>(SLE)</code> In SLE, the snap angle <i>toggle</i> was made into a toolbar button. See <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Toolbars-Overview">the User's Guide section on toolbars</a> for more info.</li>
</ol>  
<H5>The <b>Grid</b> box:</H5>
<ol>
<li><b>Size:</b> the default Grid size when making a new map document.</li>
<li><b>Intensity:</b> scales the brightness of the Grid lines. Only works in White-on-Black colour mode.</li>
<li><b>Highlight every 64 units:</b> if checked, lines on every 64th unit (or every line with Grid size 64) will be brighter.</li>
<li><b>Highlight every [ ] grid lines:</b> as above but user-defined.</li>
<li><b>Hide grid lines thinner than 4 pixels:</b> when zooming out, lines that become thinner than 4 pixels won't be seen.</li>
<li><b>Highlight ever 1024 units:</b> if checked, Grid lines on every 1024 unit will be given their own colour (brown by default).<br>It is recommended to have this on, as 1024 is the standard VBSP chunk size and may affect your optimisation planning.<br>In Hammer 4.1, this setting exists but the checkbox is hidden. It was available in earlier Hammer versions and has been re-enabled in SLE.</li>
<li><b>Dots instead of lines:</b> self-explanatory.</li>
</ol>

<H4>3D Views tab</H4>
This section deals with 3D Viewport settings shared between games.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/15de33c1-3de6-4b9b-911b-7ac92cf69d17" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<ol>
<li><b>Back clipping plane:</b> controls the maximum drawing distance in 3D.<br>In SLE, the maximum has been raised from 10k to 100k.<br>Keys 1 and 2 (by default) move the distance closer and farther from the camera in the 3D viewport.<br>Lowering this can considerably improve framerate and object selection time in 3D.</li>
<li><b>Filter textures:</b> only affects GoldSource textures. Kept for legacy reasons.</li>
<li><b>Animate models:</b> if checked, model entities' animations will play in realtime.<br><code>(SLE)</code> In SLE, this setting is also available in the View menu and the Object Properties' Model tab.</li>
<li><b>Model render distance:</b> model entities beyond this distance will render as boxes.<br>Lowering this can considerably improve framerate and object selection time in 3D.</li>
<li><b>Detail render distance:</b> detail objects (grass sprites) beyond this distance won't be drawn.</li>
<li><b>Use mouselook navigation:</b> if checked, pressing 'z' (by default) in 3D will enter flying camera mode; the mouse turns the camera and the WASDQE keys (by default) move it.<br>If unchecked, a different set of keys control the turnning and movement (see the <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Hotkeys-and-Keybinds">User's Guide section on hotkeys and keybinds</a>).<br><code>(SLE)</code> In SLE, holding down the mousewheel (mouse3) also allows turning the camera in 3D, regardless of this checkbox.</li>
<li><b>Reverse mouse Y axis:</b> self-explanatory.</li>
<li><b>Forward speed:</b> the normal max speed of the camera.<br><code>(SLE)</code> In SLE, holding down Shift boosts the camera speed.</li>
<li><b>Time to top speed:</b> the acceleration period of camera speed from 0 to the above value.</li>
<li><b>Reverse seelction order:</b> relevant for some graphics cards. If checked, the first selected object will be the one farthest from the camera (if objects overlap in the view). Toggle this setting if you experience problems like that.</li>
<li><b>Camera FOV:</b> self-explanatory.</li>
<li><code>(SLE)</code> <b>Show missing materials as error texture:</b> if checked, faces and decals that refer to missing <i>VMTs</i> will be rendered with a cyan-graphite checkerboard; otherwise they will be white.<br>Faces and decals that refer to existing <i>VMTs</i> with missing <i>VTFs</i> will still be rendered with the purple-black checkerboard.</li>
</ol>

<H4>Materials tab</H4>
This section deals with material loading settings that are specific to the game config.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/5c9eecdf-b9c5-4cf3-a39b-e2b6d268e19c" WIDTH="574" HEIGHT="732" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<ol>
<li><code>(SLE)</code> <b>Configuration:</b> this drop-down list selects the game config for which the material settings will be saved.</li>
<li><code>(SLE)</code> <b>Material browser favourites list:</b> materials in this list will show in the <b>Favourites mini-browser</b> on the right side of the main <b>Material browser</b>. They are meant to provide quick access to commonly used materials.<br>The <b>Add</b> button opens the Material browser for texture selection.<br>The <b>Remove</b> button removes the highlighted material from the list. See more info in <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Favourite-Materials">the User's Guide section on the Favourites</a>.</li>
<li><b>Material folders excluded from the browser:</b> the folders in this list will not appear in the Material browser or the 3D View (will show as missing).<br>The folders marked as <i>(FGD)</i> were added because they are specified in one of the loaded FGDs via the <i>@MaterialExclusion</i> block.</br><code>(SLE)</code> In SLE, the old tree-style folder browser was replaced with a folder name input prompt.</li></br><code>(SLE)</code> In Hammer 4.1, the <i>models\</i> folder is always excluded (this is hardcoded). In SLE, it is excluded via the aforementioned FGD block, and is no longer hardcoded.</li>
<li><code>(SLE)</code> <b>Material browser cache size:</b> controls the caching of textures in the Texture Browser. Lower values reduce RAM usage but make the browser fetch new textures more often.</li>
</ol>

<H4>Compiling tab</H4>
This section deals with compile tools and paths that are specific to the game config.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/865e99ce-b14e-4c69-bdaa-eef2ba4c4c13" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<ol>
<li><b>Configuration:</b> this drop-down list selects the game config for which the compile tools and paths will be saved.</li>
<li><b>Game executable:</b> the exe file of the base game. Used to automatically launch the game after compiling.<br>Accepts relative  and absolute paths.</li>
<li><b>BSP executable:</b> the BSP compiler which creates the core map file.</li>
<li><b>VIS executable:</b> the VIS compiler which calculates visibility for optimisation and other important uses.</li>
<li><b>RAD executable:</b> the RAD compiler which calculates the lighting.</li>
<li><b>Place compiled maps here before running the game:</b> if the map sources (VMF files) are kept separately from compiled BSPs, the maps will be placed in this folder.</li>
</ol>
<code>(SLE)</code> In SLE, all file/folder browsers were replaced with full-style browser instead of the old tree-based one.

<H4>Colors tab</H4>
This section deals with colour settings that are shared between games.
<br>
<code>The customisable colours and the Color tab code was made and shared by the now-defunct SDK-2013-Hammer project and adapted for this project.</code>
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/a2ddbd7d-531e-4b9e-b545-419b804fde4a" WIDTH="574" HEIGHT="732" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<ol>
<li><b>Custom colors:</b> if checked, the colours will be read from the controls below. Otherwise stock hardcoded colours will be used.</br>Unchecking this also resets the custom colours to be equal to stock colours.</li>
<li><b>2D Color scaling checkboxes:</b> if checked, the colour of their respective choices will be scaled by the <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Options#the-grid-box">2D Views Intensity value</a>.</li>
<li><b>Colors controls:</b> clicking these will bring up the colour picker to assign the chosen colour.</li>
</ol>