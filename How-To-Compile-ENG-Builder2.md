### 1.  Installing **MSYS2** 
* 1a. Download here: (64-bit is recommended)<br/>
  64-bit: https://github.com/msys2/msys2-installer/releases/download/2021-02-28/msys2-x86_64-20210228.exe<br/>
  32-bit: https://github.com/msys2/msys2-installer/releases/download/2020-05-17/msys2-i686-20200517.exe
* 1b. If this link is dead, go to https://github.com/msys2/msys2-installer/releases/latest and click on the link that ends in **.exe** (not .sfx.exe)
* 1c. Run the installer
* 1d. Uncheck "Run msys" after it's finished installing

### 2. Installing sm64pcBuilder2
* 2a. Download here: https://sm64pc.info/sm64pcbuilder2/
* 2b. Open the downloaded folder, drag the .exe into a newly created folder (we'll call it sm64pcbuilder2 in this guide)

### 3. Setup MSYS location in Builder2
* 3a. Open the **sm64pcBuilder2.exe**
* 3b. (If msys is not in the root of a drive, eg. C, D, etc. and/or the folder was renamed from msys64/msys32 to something else)<br/>
Select your msys folder

### 4. Ensure these options are selected
* 4a. On the Source page: **Click Render96ex** branch: **Alpha**
* 4b. On the S. (Savable) Options page: **CHECK** "Download Only Latest Changes": "Repo" to speed up repo download and save a bit of space, and (if you want) change any other options on the Options page

### 5. Secure a copy of Super Mario 64 (US) (We will never tell you how to do this)
* It should be a **.z64**, **.n64** or **.v64**
* If you have an .exe instead of an .n64 / .z64 / .v64 delete it, run an antivirus scan if you tried to run it before
* If you have a .v64 or .n64, Builder2 converts those to .z64 when you select them, so you don't need to worry about that anymore
* If you get an error about the baserom having the wrong hash, that means the ROM you selected is extended or a ROM hack. Ensure you're providing an unmodified ROM
* 5a. Hit Download
* 5b. Select your ROM (Builder2 will rename it for you when you select it)

### 6. Navigate to the "Models" or "Conversions" page of the builder and hit Install or Update Render96 and (if not installed yet) Install Goddard<br/>
*To keep using the new Goddard head by BWGLite hit Install/Update Render96 and Install Goddard each time after you hit Clear Repo on the Manage page—the flying Mario head is not part of the external DynOS Render96 model pack that Builder2 backs up when clearing repo/us_pc*
* 6a. The Model Pack build option should automatically get selected. It makes the pack look correct, so it's advised you keep it selected
* 6b. On the Options page: **CLICK** "High FPS" and/or "Texture Fix"
* 6c. ~~Go to the "Patches" page, there you will find different patches to change the game around a bit.~~ Currently there is no known patch that works with alpha, but that will surely change in the future
* 6d. Go to the "Textures" page, here you can pick a texture pack for your game
* 6e. Hit **Compile**, and that should be it

### 7. A desktop shortcut will be created by default and the build folder should pop up from your Render96ex-alpha repo folder.
This should contain the game .exe (sm64.us.f3dex2e) and all of the files needed. Make sure you keep these files with the sm64.us.f3dex2e .exe file if you want to move them! You may also click the **Launch** button next to the Compile button to launch the game.


Voila, the build should be done. Enjoy!