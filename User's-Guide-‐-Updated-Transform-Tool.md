`Source Level Editor 2.104`
<H4>Tool overview</H4>
The <b>Transform</b> Tool and dialogue have been updated with a few new options.
<br><br>
<P STYLE="text-align : center;" ALIGN=CENTER>
<IMG SRC="https://github.com/user-attachments/assets/6abfd2c2-6237-4735-a70d-0375edf4568d" VSPACE="0" HSPACE="0" BORDER="0"></P>
<P STYLE="text-align : left;" ALIGN=LEFT>
<ol>
<li>The inputted Values are saved and retrieved on the next use. This allows for repeating operations without re-typing the same Values;</li>
<li>conversely, the <b>Reset</b> button clears the Values instantly;</li>
<li><b>Sky scale</b> locates the map's sky_camera and uses its scale to calculate the transformation scale, as 1 / [sky_camera's scale]. This was added to make conversions for 3D Skybox faster;</li>
<li>the <b>Individually</b> checkbox toggles the individual transformation mode in which, should you have several objects selected, each will be scaled or rotated around its own bounds center rather than the shared selection's bounds center;
<li><b>Lock Texture Scale</b> is a copy of the same toolbar button (see the <a href="https://github.com/Cvoxalury/source_level_editor/wiki/User's-Guide-%E2%80%90-Toolbars-Overview">user's guide section on the toolbars</a>). Again, this was added to aid in 3D Skybox conversion, as it most often requires locking the texture scale. Now it can be controlled without leaving this dialogue;</li>
<li><b>Scale model entities</b> - if checked, any model entities that have a <i>modelscale</i> keyvalue will have it changed to the transformation scale.</li>
</ol>