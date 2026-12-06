![GitHub Release](https://img.shields.io/github/v/release/akbrucke/Follower?color=%23FFFFFF) [![Windows](https://custom-icon-badges.demolab.com/badge/Windows-0078D6?logo=windows11&logoColor=white)](#) [![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)](#)

# Follower
<p align="center">
   <img width="656" height="131" alt="FollowerLogo" src="https://github.com/user-attachments/assets/0b0b14ee-461a-44bb-9a54-a3c3c9762ec4" />  
</p>
Analog-modeled post-metal amp sim suite using JUCE Framework, vibe-coded and then refined with a human touch   

## Overview & Design Philosophy
Follower is a complete guitar amplifier and effects workstation engineered to recreate the monolithic, atmospheric guitar tones of Cult of Luna's landmark album Salvation. Rather than isolating a single amplifier in a sterile studio chain, Follower models the entire signal path: Boutique op-amp overdrive and pre-amplifier modulation, delay, and reverb straight into two switchable, volume-matched 100-watt tube heads, four cabinet IRs provided by **Deathblossom Audio**, and a true stereo post-cabinet implementation of Dusk Audio's Tape Echo.  

A defining element of the Salvation sound is running time-based effects ahead of high-headroom, saturating tube preamps so that tremolo swells, analog delay repeats, and cavernous reverb tails bloom organically into power-tube compression. Follower pairs this pre-amp pedalboard with independent parameter recall for both the Trainer Mark III and Rocker 100 amp heads, plus three collapsible drawers that keep the workspace compact until you need to tweak. 

## Features

### Pedals
**Overdrive**: In front of the amps resides a component-modeled rare boutique Swedish overdrive pedal that was key to the guitar sound on Salvation. This circuit has been modded with two additional controls: **Fatness** and **Voltage**.
Even without these mods, this rare overdrive is special when combined with the amps it feeds.  

Also in front of the amp (in true post-metal fashion) are three time-based effects: **Tremolo**, **Analog Delay**, and **Hall Reverb**. Using these effects before the amps on high gain settings creates huge swells of lo-fi ambience, and using them in front of the amps set clean creates beautiful and delicate tones that feel amazing to play.  

### Amps
Two analog-modeled 100-watt amps are the centerpieces of Follower:

Amp 1: **Trainer Mark III** - a Canadian-made all-tube circuit offering loud, punchy cleans with a full midrange, and wonderful breakup when pushed with the overdrive pedal. It features a Treble Boost switch that compliments the tone perfectly.  

Amp 2: **Rocker 100** - a British 2-channel all-tube beast; much warmer and rounder sounding than the Trainer. Capable of delivering full-on fuzzy doom metal rhythm tones when combined with the overdrive pedal (and its Fatness mod.) The clean channel reacts organically with the pre & post FX.

### Cabinets & IR Loader
The plugin features four high-quality cabinet IRs captured by [**Deathblossom Audio**.](https://www.instagram.com/deathblossomaudio) These cabinets pair perfectly with Follower, offering a range of tonalities useful for post-metal and beyond.  

Follower also has a **built-in IR loader** for use with external IRs, as well as a bypass, which disables cabinet simulation with automatic −12 dB level compensation for external IR loaders.

### Stereo Tape Echo
After the cabinet, in true stereo, lives an implementation of the incredible **Tape Echo** by [**Dusk Audio.**](https://github.com/dusk-audio/dusk-audio-plugins) This open source 3-head tape echo and spring reverb engine is the final piece of the puzzle in Follower, adding warm, lush width and dimension to its already huge post-metal tonality. This section of the plugin is easy to get lost in - be warned!  

*Licensing notice: Tape Echo by Dusk Audio is released under the GPLv3 license, the same license that Follower is released under.*  

### Utility Features
Lastly, Follower includes an effective noise gate, with a toggle for fast or slow release, high-pass/low-pass filters, for getting mix-ready tones, a collapsible chromatic tuner with mute function, and a preset browser, for browsing, saving, and flipping through presets.  

## Screenshots  

<img width="1270" height="730" alt="Follower v1 1 0" src="https://github.com/user-attachments/assets/d1067459-650b-40f1-beb3-aa008aaf4be3" />  

## Installation
Currently, Follower is released for Windows (VST3, Standalone) and Linux (CLAP). Mac releases coming soon. To grab the latest prebuilt release, head to the [releases page.](https://github.com/akbrucke/Follower/releases)    

If building from source, Follower uses CMake and automatically fetches JUCE and CLAP (if needed) during configuration.   

## Building from Source (Windows)  

### Prerequisites
* **Git**
* **CMake 3.22 or newer**
* **Visual Studio 2022** (Community Edition or newer) with the **Desktop development with C++** workload installed

### Build Steps

1. Clone the repository
   
2. Open a terminal in the root folder and run  
`cmake -B build -G "Visual Studio 17 2022" -A x64`  
And then compile the release build:  
`cmake --build build --config Release`

3. Locate & Install the VST3 Plugin  
The finished VST3 bundle/CLAP plugin will be located in `build\Follower_artefacts\Release`  
Copy `Follower.vst3` into your system VST3 folder so your DAW can detect it.  
On Windows, this would be: `C:\Program Files\Common Files\VST3\`  
Or, for Standalone, copy `Follower.exe` into `C:\Program Files\Hanging Puppet Audio\Follower`  
***Note:** for Standalone, you will need to point CMakeLists to your local ASIO SDK folder in order to build with ASIO.*  

## Building from Source (macOS, Apple silicon)

### Prerequisites
* **Xcode Command Line Tools**  
* **Homebrew**  
* **CMake 3.22 or newer**  
* **Ninja**  
(Full Xcode is not required)  

### Build Steps

1. Clone the repository  

2. Open a terminal in the root folder and run  
`cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release`   
then `cmake --build build`  

3. Locate & Install the VST3/AU Plugin  
The finished VST3/AU bundles will be located in `build\Follower_artefacts\Release`  
Copy `Follower.vst3` into your system VST3 folder so your DAW can detect it.  
On macOS, this would be: `~/Library/Audio/Plug-Ins/VST3/`  
Or, for AU, copy `Follower.component` into `~/Library/Audio/Plug-Ins/Components/`  
***Note:** macOS builds for Panorama are untested currently*  

## Building from Source (Linux)  

### Prerequisites  

- Follower requires standard C++ build tools along with X11, FreeType, ALSA, and WebKit/GTK to compile CLAP targets on Linux. The CMakeLists.txt automatically fetches JUCE and CLAP.  

### Build Steps  

1. Clone the repository  

2. Open a terminal in the root folder and run:  
`cmake -B build -DCMAKE_BUILD_TYPE=Release`  
And then compile the CLAP release target:  
`cmake --build build`  

3. Locate & Install the CLAP Plugin  
The finished CLAP binary will be located at `build/Follower_artefacts/Release/CLAP/Follower.clap`  
Copy `Follower.clap` into your local CLAP folder so your DAW can detect it:  
`~/.clap` 

## Changelog  
FOLLOWER v1.1.0 (November 27, 2026)  
-Added Windows installer  
-Added Linux CLAP plugin  
-Added full standalone version of the amp sim  
-Added chromatic  tuner  
-Added preset browser to plugin UI  

FOLLOWER V1.01 (November 24, 2026)  
-Improved graphics rendering  
-Fixed drawer toggle LED states  

FOLLOWER V1.00 (November 24, 2026)  
-Released

