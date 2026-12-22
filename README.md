# MPC SpatialClock

Audio renderer for MPC-BE (fork of MPC Audio Renderer): decodes TrueHD Atmos and E-AC-3 Atmos on the PC and sends them as objects through Windows Spatial Sound (Dolby Atmos for home theater), with ReClock-style audio sync to the display refresh.

**Install**

1. Unzip the folder somewhere permanent.
2. Right-click `Installer.bat` → Run as administrator.
3. MPC-BE: Options → Audio → Audio renderer: "MPC SpatialClock (external)".
4. MPC-BE audio decoder: TrueHD and E-AC-3 pass-through ON, DTS and AC-3 OFF.
5. Windows: HDMI output → Spatial sound → "Dolby Atmos for home theater".

To remove it: `Uninstaller.bat`, as administrator.

Windows 10/11 x64. Source: this repository (GPL-3.0). Includes OpenJOC (Apache-2.0).

Thanks to Ledzioo ([his fork](https://github.com/Ledzioo/MPC-SpatialClock)) for the fixes to 5.1 / stereo TrueHD, E-AC-3 without Atmos (now decoded by FFmpeg) and the end of playback.

Download: [latest release](https://github.com/DocCharky/MPC-SpatialClock/releases/latest). Renderer code: `src/filters/renderer/MpcAudioRenderer`; decoder: `src/ExtLib/thdatmos`.

No support, sorry.
