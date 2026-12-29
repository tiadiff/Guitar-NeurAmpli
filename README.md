# NeurAmpli: guitar amp simulator for Windows

[![Latest release](https://img.shields.io/github/v/release/tiadiff/Guitar-NeurAmpli)](https://github.com/tiadiff/Guitar-NeurAmpli/releases/latest)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6)
[![MIT license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Plug the guitar into your audio interface and play through an amp, a cabinet and a pedalboard, with a tuner, a looper, a metronome and a backing track player around them. NeurAmpli is a standalone program: no DAW and no plug-in host. All the sound processing is written in VB.NET, and it is here to be read.

![NeurAmpli, a guitar amp simulator for Windows: gain, tone and master knobs, effects, presets and recording](docs/images/neurampli-guitar-amp-simulator.png)

**[Download](https://github.com/tiadiff/Guitar-NeurAmpli/releases/latest)** · [Quick start](#quick-start) · [Signal chain](#signal-chain) · [Latency](#latency) · [Build from source](#build-from-source)

## Features

- **Amp and cabinet.** Tube-style drive with bias, three-band tone control and a simulated 4x12 cabinet.
- **Pedals:** compressor, chorus, tremolo, tape delay and reverb, plus a noise gate. Drag them to change their order while you play.
- **Presets:** Clean Tone, Crunchy Heaven and Heavy Metal, and three slots for your own sounds.
- **Tuner** with eight tunings: standard, half and whole step down, Drop D, Drop C, DADGAD, Open G and Open D.
- **Practice tools:** a looper of up to two minutes, a metronome, and a player for MP3, WAV and AIFF backing tracks.
- **Recording** of what you hear, to a WAV file.

![NeurAmpli with its pedalboard, looper, metronome, tuner and backing track player open around the amplifier](docs/images/neurampli-pedalboard-tuner-looper.png)

## Quick start

1. Download the archive from the [latest release](https://github.com/tiadiff/Guitar-NeurAmpli/releases/latest) and extract it. It is a RAR file: Windows 11 opens it, on Windows 10 use 7-Zip or WinRAR.
2. Start `NeurAmpli.exe`. It needs .NET Framework 4.8, which Windows 11 and up-to-date versions of Windows 10 already have.
3. Choose the input where the guitar is connected and press **ON**. Start with the volume low.
4. Pick a preset and turn the knobs.

**To save your sound,** right-click one of the *USR* buttons. A left click brings it back.

**To record,** press the round button next to *REC*. The recording is `Rec.wav`, in the folder of the program, and the next one replaces it.

## Signal chain

| Stage | What it does |
| :--- | :--- |
| Input | High-pass filter and noise gate |
| Compressor | Follows the level of the signal, with adjustable threshold and ratio |
| Drive | `tanh` saturation with an offset, which adds even harmonics like a tube. It runs at twice the sample rate to reduce aliasing |
| Tone | Three peaking filters: bass, mid and high |
| Cabinet | Six filters in series that imitate a closed 4x12 and its microphone |
| Chorus | Modulated delay with cubic interpolation |
| Tremolo | Volume moved by a low-frequency oscillator |
| Tape delay | Echo whose repeats become darker |
| Reverb | Eight taps with damping of the high frequencies |
| Output | Limiter, meter and recording |

The engine works at 192 kHz, in mono.

<details>
<summary>Diagrams of the processing</summary>

![Diagram of the effects chain of NeurAmpli: drive, equalizer and cabinet, chorus, tremolo, delay and reverb](docs/images/dsp-effects-chain.webp)

![Diagram of the filters of NeurAmpli: input, tone, cabinet and oversampling](docs/images/dsp-filters.webp)

![Diagram of the noise gate, compressor, limiter and recording of NeurAmpli](docs/images/dsp-gate-compressor-recording.webp)

</details>

## Latency

- **EXCLUSIVE on:** the program has the sound card for itself, with an output buffer of 10 ms. Other programs are silent.
- **EXCLUSIVE off:** the output buffer is 15 ms, and you can play along with a browser or a music player.

The input adds buffers of 20 ms, and your audio interface adds its own delay. ASIO is not supported yet.

## Build from source

You need Visual Studio 2022 with *.NET desktop development*. Open `GuitarAmp.slnx` and build: the NuGet packages are downloaded by themselves. Or, from the *Developer PowerShell*:

```powershell
git clone https://github.com/tiadiff/Guitar-NeurAmpli.git
cd Guitar-NeurAmpli
msbuild GuitarAmp/GuitarAmp.vbproj -restore -p:RestorePackagesConfig=true -p:SolutionDir="$PWD/" -p:Configuration=Release
```

The processing is in [`GuitarAmpEffect.vb`](GuitarAmp/GuitarAmpEffect.vb), the tuner in [`TunerEngine.vb`](GuitarAmp/TunerEngine.vb). [NAudio](https://github.com/naudio/NAudio) handles the sound card.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and the [changes of each version](CHANGELOG.md). ASIO support, impulse responses for the cabinet and new pedals are welcome.

## License

[MIT](LICENSE). You can reuse the audio code in your own projects.
