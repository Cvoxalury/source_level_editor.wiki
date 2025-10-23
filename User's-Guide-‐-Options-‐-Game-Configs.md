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