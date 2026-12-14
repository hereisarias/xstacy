# XSTACY

A bass growl synth by SMR, built for the 2012 dubstep sound and anything melodic after it.
VST3 for Windows and macOS, plus Audio Unit on Mac. Works in FL Studio, Ableton Live, Bitwig, Logic and other hosts.

Website: https://smrxstacy.online

## Download
Get the latest installer from [Releases](https://github.com/hereisarias/xstacy/releases/latest).
- **Windows:** `XSTACY_Setup_vX.exe` (VST3, standalone app, updater)
- **macOS:** `XSTACY_vX_mac.pkg` (VST3, Audio Unit, standalone app; Apple Silicon and Intel)

## Features
- 3 stereo wavetable oscillators with on / off switches and wavetable cycling, 76 wavetables (growl, brostep, riddim, tearout, melodic, analog, spectral)
- Warp modes per oscillator: Bend, Sync, Mirror, Asym, Quantize, Smear, Spectral Filter, Odd/Even, and FM / AM / RM / PD between A and B
- Up to 16 notes at once, with poly, mono and legato modes, glide, sustain pedal, pitch bend and velocity
- Up to 64 unison voices with Serum-style detune and stacking
- Waveshaper with a drawable curve, 14 filter types (including clean, in-tune comb filters) and stacked distortion
- Serum 2 style filter routing: each oscillator goes to Filter 1, Filter 2, both, or direct
- 6-band spectral gate (resolution up to 4096)
- Serum 2 style FX rack: add the effects you want (up to 5 copies each, Alt+click duplicates) and drag them into any order (the sound follows the order).
  OTT, Corpus resonator, spectral gate, pitch shifter, chorus, phaser, flanger, 3-band delay, reverb, EQ,
  distortion, filter and Hyper / Dimension. Chorus, phaser, flanger and delay sync to tempo.
- 4 LFOs with a drawable shape editor (up to 64 points, bendable curves, grid snap, shape presets),
  tempo-synced rate knob, reverse, one-shot envelope mode and rise; drag-and-drop modulation
- Mod wheel, aftertouch, velocity and key as modulation sources; right-click any knob to type an exact value
- Two warp slots per oscillator; FM and PD pick their source oscillator (A, B or C, including itself)
- Clean three-column oscillator layout; less-used controls tucked under ••• buttons
- Band-limited wavetables (10 mip levels) keep high notes and FM free of aliasing
- Undo / redo for every change, master pitch, a display for each envelope
- Custom skins: colours, background art, panels, buttons, switches and filmstrip knobs, shared as .xskin files
  ([skin template](XSTACY_Skin_Template.xskin), how-to on the [website](https://smrxstacy.online/#skins))
- 29 factory presets, 6 themes and a resizable window
- Every control can be automated in your DAW; built-in update notifications

## Install
1. Run the installer. If Windows SmartScreen warns, click "More info", then "Run anyway". On a Mac, go to System Settings > Privacy & Security > "Open Anyway".
2. In FL Studio, open Options > Manage plugins > Find installed plugins.
3. Load XSTACY on a channel.
