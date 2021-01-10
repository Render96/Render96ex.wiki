Instructions from sm64ex provided by [fgs](https://github.com/fgsfdsfgs/sm64ex/wiki/Compiling-for-Nintendo-Switch), edited by dorfdork

### 1. Build the game for your native platform.
See [the upstream wiki](https://github.com/sm64pc/sm64pc/wiki) for directions. Needed to get the tools required to build the game. If you're using MSYS2 on Windows, switch to the MINGW64/32 environment and build it there.

### 2. Obtain the toolchain and dependencies.
You will need the latest version of devkitA64 and some Switch portlibs. You can install the dependencies using dkp-pacman:
```
(dkp-)pacman -S devkitA64 devkitpro-pkgbuild-helpers libnx switch-tools switch-mesa switch-libdrm_nouveau switch-sdl2
```

### 3. Build.

Obtain the Render96ex Alpha source code by executing the following:
```
git clone https://github.com/Render96/Render96ex.git -b alpha
cd Render96ex
```

Then execute the following command.

```
make TARGET_SWITCH=1 -j4
```
There are additional options that can be enabled at compile time by appending them to the `make` invocation, e.g.
```
make TARGET_SWITCH=1 BETTERCAMERA=1 NODRAWINGDISTANCE=1 -j4
```

Check out the [build arguments](https://github.com/Render96/Render96ex/wiki/Build-Arguments) page for a full list of build flags

Make sure you copy the res folder along with the NRO!

### 4. Run.
The NRO is in `build/{lang}_nx`. Rename it to `sm64.nro` and copy it to `sdmc:/switch/sm64`. Run using hbmenu.

### Additional info
By default A/B is bound to B/Y, because switch-sdl2 swaps A/B and X/Y to match the X360 positions and I don't like the fix I used in `oldtesting`.
To rebind to A/X, either use the in-game menu or set these two lines in sm64config.txt:
```
key_a 0026 1001 1103 
key_b 0033 1003 1101 
```