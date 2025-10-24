`Source Level Editor 2.104`
<H4>Overview</H4>
Source Level Editor (SLE) generally follows the same setup process as Hammer 4.1, with notable differences being the Game Config setup, and storing its settings in a separate registry folder; as such, it does not import/inherit program settings from the existing Hammer installation.
<br>
SLE also does not overwrite any existing files for either Hammer or any alternative forks. It is self-contained.
<H4>I. Setting up SLE from scratch</H4>
The following section assumes the user never set up their Hammer before trying SLE.
<ol>
<li>The contents of the downloaded SLE release should be unpacked to the "bin" folder of the target base game, i. e. in the same folder where Valve's Hammer exe is located. For example, if working under <i>Source SDK Base 2013</i> (or a mod for it), SLE should be unpacked to <u>[Steam install directory]\Steamapps\common\Source SDK Base 2013 [Singleplayer or Multiplayer]\bin\</u>.</li>
<li>Launching SLE (i. e. level_editor.exe) should bring up a user prompt about first-time setup. It will explain that the game configuration needs to be created in the Options, and suggest opening the help page (which is this page, the one you're reading).</li> Either way, the <b>Configure Editor</b> window will open.</li>
<br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<br>
<IMG SRC="https://github.com/user-attachments/assets/92d81320-af99-4799-bc75-7acf87722790" WIDTH="574" HEIGHT="732" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<li>At the top of the <b>Configure Editor</b> window, click the <b>Edit</b> button. It will show the list of Configurations (empty at this point). Click <b>Add</b> to create a new config and enter its name, then close 'Edit Game Configurations' dialogue.</li>
<li>Now that there is an active config, all the config fields will become editable.
<ol type=1>
<li>Start by adding Game Data files; press <b>Add</b> to the right of the empty list titled <FONT COLOR="NAVY"><b>Game Data files</b></FONT>.<br>The Game Data files, or FGD files, contain all the information about a game's entities that the editor needs. For example, all <i>Half-Life 2</i> entities are described in <b>halflife2.fgd</b> located in the <u>[Steam install directory]\Steamapps\common\Half-Life 2\bin\</u> directory. Mods typically provide their FGDs in the mod's folder.
<br><i>Note: SLE comes with its own FGD file located in the editor's sub-folder. It is loaded automatically after the game FGDs. <u>Do not</u> add it manually to the list here.</i>.
<br>After you've located the necessary FGDs in the file browser and added them, they should appear in the list titled <i>Game Data files</i>. You can double-check the validity of these files by selecting them in the list, then clicking <b>Edit</b> button to the right. The FGD should be opened in the default text editor of your system (you do not need to edit it at this point).</li>
<li>The <FONT COLOR="NAVY"><b>Texture Format</b></FONT> option at this time contains only one choice, <i>VMT (Source)</i>. You can ignore this option now.</li>
<li>The <FONT COLOR="NAVY"><b>Map Format</b></FONT> option offers three choices: <i>Half-Life</i>, <i>Half-Life 2</i> and <i>Team Fortress 2</i>.<br>The first one is experimental/unfinished and exists for loading/saving <i>Half-Life</i>'s RMF files; you are unlikely to need it.<br>The second one is the standard choice for <i>HL2</i>, <i>Source SDK Base</i>, <i>Portal</i>, <i>CS:S</i>, <i>DOD:S</i>, mods like <i>Mapbase</i>, and most other cases you're likely to come across.<br>The third one, for <i>Team Fortress 2</i>, is <b>necessary</b> when making maps for <i>TF2</i> or its mods. Maps saved in this format won't work for other games.
<li><FONT COLOR="NAVY"><b>Default Point Entity</b></FONT> is the entity that appears by default when using the Entity Tool. You should set it to something you're likely to use often, such as <b>prop_static</b>. The options available here depend on the loaded FGD.</li>
<li>Likewise, <FONT COLOR="NAVY"><b>Default Solid Entity</b></FONT> is the default entity a brush (a.k.a. solid) turns into when using <b>To Entity</b> command. Again, set it to something you use often, such as <b>func_detail</b>.
<li><FONT COLOR="NAVY"><b>Entity Class Quick Access 1-4</b></FONT> is a new addition in SLE. Entities chosen here will be available at the <b>Quick Access</b> button in Object Properties. This is convenient for setting a point or solid entity's class to something you also use often, such as triggers or func entities. You can also just ignore it if you're not going to use Quick Access.</li>
<li><FONT COLOR="NAVY"><b>Default texture scale</b></FONT> is the scale of the textures assigned to new brushes. If the majority of your textures is 512x512 (common size for <i>HL2</i>'s era), 0.25 is a good scale. For 1024x1024, 0.125 may be more convenient. Note that if a VMT has <i>%defaultscale</i> [float] defined, that will be used instead when assigning that material to a brush face.
<li>Likewise, <FONT COLOR="NAVY"><b>Default lightmap scale</b></FONT> is assigned to newly created faces (and can be changed at any later point in the Face Edit Tool). 16 is a good default value, although 32 is also likely to look acceptable while reducing compiled map size.</li> 
<li><FONT COLOR="NAVY"><b>Cordon Texture</b></FONT> is assigned to map-sealing Cordon brushes when using the Cordon tool. The default texture, <b>tools/toolsskybox</b>, will make the Cordon act like the skybox, which is a common choice.</li>
<li><FONT COLOR="NAVY"><b>Game Executable Directory</b></FONT> should point to the directory with the base game's exe file, such as <b>hl2.exe</b>. The default path is a relative path pointing at the folder "above" the editor directory.</li>
<li><FONT COLOR="NAVY"><b>Game Directory</b></FONT> is where your game/mod files are located, and the <b>GameInfo.txt</b> file.</li>
<li><FONT COLOR="NAVY"><b>Map Sources (VMF) Directory</b></FONT> is where your game/mod's map sources will be saved.</li>
</ol>
 <li>After you're done with the Game Configs, don't exit the <b>Configure Editor</b> window; switch to the <b>Compiling</b> tab and select the game config you've just created.
<br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/bf56f2a3-695f-4906-81b5-91b361a356e7" WIDTH="574" HEIGHT="732" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<ol type=1>
<li>The <FONT COLOR="NAVY"><b>Game Executable</b></FONT> path should point to the exe file of your game/mod, like <b>hl2.exe</b> for <i>HL2</i> or <i>Source SDK Base</i>, <b>portal.exe</b> for <i>Portal</i> or <b>tf2.exe</b> for <i>TF2</i>. It would be located in the same directory you browsed for the Game Directory option before.</li>
<li>The <FONT COLOR="NAVY"><b>BSP executable</b></FONT>, <FONT COLOR="NAVY"><b>VIS executable</b></FONT> and <FONT COLOR="NAVY"><b>RAD executable</b></FONT> all point to the three main compiling tools: <b>vbsp.exe</b>, <b>vvis.exe</b> and <b>vrad.exe</b>. The default paths look for them at the editor's location. If you use custom compilers, replace the default paths with paths to your compilers.</li>
<li>The <FONT COLOR="NAVY"><b>Place compiled maps here before running the game</b></FONT> refers to the directory where compiled BSP files should be copied to. Most likely this will be your game/mod's <b>maps\</b> directory.</li>
</ol>
<li>After setting up Game Configs and Compiling, you should be all set. Click OK to save your changes and start the editor.
<br>After it's loaded, you can open the Tools->Options menu again to either change anything or set up non-game specific editor settings in the other Options tabs. These are covered in detail in the <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Options">User's Guide section on new options</a>.</li>
</ol>
<H4>II. Setting up SLE from existing Hammer installation</H4>
This section assumes Hammer 4.1 already has a config and was used in the past.
<br>
<ol>
<li>The contents of the downloaded SLE release should be unpacked to Hammer's location, i. e. the \bin\ folder of the target base game.<br>All of SLE's files are named differently from Hammer's, and there shouldn't be any file overwrite prompts. If there are, double-check you're doing everything right.</li>
<li>If you used Hammer 4.1 before, you should already have Game Configurations stored in a GameConfig.txt file at Hammer's location. SLE will look it up. There won't be a prompt about first-time launch.</li>
<ol type=1>
<li>If you are not going to use the <b>Entity Quick Access</b> functionality (which is currently the only setting saved into the config by SLE and not recognised by Hammer), you can simply reuse the old config.</li>
<li>If you need to change anything in the configs, simply open Tools->Options menu once SLE is loaded.
<br>Once you're done, the edited configs will be saved into a separate file (the same one that would be created if starting from scratch - <br><u>[editor location]\level_editor\cfg\GameConfig.txt</u>.
<br>
<br>As such, this file won't be overwritten by Hammer 4.1, if you ever use it again, and SLE in turn won't interfere with Hammer 4.1.  
<br>Essentially, having a pre-existing Hammer install is the easiest way to set up SLE.
</li>
</ol>
<li>Do note that only <i>Game Configurations</i> can be imported automatically from Hammer 4.1. Non-game specific editor settings - such as Viewport settings - are stored in the Windows registry.<br>SLE uses its own registry folder to store settings - you'll need to set them up again to your liking.<br>You can find information on updated editor options in the <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Options">User's Guide section on new options</a>.</li>
</ol>  