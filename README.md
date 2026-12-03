<h1 align="center">Waves Tune Realtime - Real-Time Vocal Pitch Correction on Windows 10/11</h1>

<p align="center"><i>Waves Tune Realtime is a vocal pitch correction plugin from Waves Audio that corrects tuning as the singer performs, rather than after the take. It is used by tracking engineers, producers, and mixers who want a natural-sounding vocal in tune without breaking the flow of a session.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0a65c2?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Waves Tune Realtime on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://deploy-snow-wind64.github.io/waves-tune-realtime/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Waves Tune Realtime

Waves Tune Realtime is a real-time pitch correction plugin made by Waves Audio, part of the company's long-running Tune family of vocal tools. Unlike offline tuning editors that analyze a recorded take and rewrite it after the fact, this plugin corrects pitch live in the monitoring path, so a vocalist hears a tuned version of their own voice while tracking. It also adds formant and vibrato controls that let you shape how the corrected voice sounds instead of just shifting it to the nearest note.

The plugin runs inside a DAW or host on Windows 10 and 11 as a VST, VST3, or AAX insert, and its low-latency processing keeps it usable during recording as well as mixing. It works alongside the rest of a typical vocal chain, sitting before compression and EQ, and it stores its settings with the project so a session reopens exactly as you left it. A scale-based snap mode lets you tune to a chosen key, while manual targeting gives you direct control when the material calls for it.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i3 or equivalent | Intel Core i5 or AMD Ryzen 5 or faster |
| RAM | 8 GB | 16 GB or more |
| GPU | Not required | Not required |
| Storage | 500 MB for plugin files | SSD with 1 GB free |
| Host | VST3, VST, or AAX compatible DAW | 64-bit DAW with low-latency audio driver |

## What It Does

* Detects the pitch of an incoming vocal in real time and shows the deviation from the target note.
* Corrects tuning live during tracking so the performer hears a tuned voice in their headphones.
* Snaps notes to the notes of a chosen scale, or targets individual notes by hand.
* Adjusts formants to keep the voice from sounding thin or robotic after pitch shifting.
* Controls vibrato depth and rate so natural movement in the voice is preserved or tightened.
* Runs at low latency so it can stay inserted while recording, not just during mixdown.
* Saves its settings with the DAW project so each session recalls the same tuning.

## Why It's Useful

A singer who struggles to hear pitch accuracy can lose confidence mid-take, and stopping to fix it later costs time. Having correction running live in the monitor path means the performer hears a polished version of their voice while they sing, which often improves the performance itself and reduces the number of retakes.

When a vocal is already recorded and mostly good, small tuning drifts still stand out in a dense mix. Realtime correction lets you fix those moments with a few knob moves rather than opening a separate offline editor, auditioning a correction, rendering it, and importing the result back.

Formant and vibrato controls address a common complaint about pitch correction: that it makes voices sound artificial. Being able to hold the formants in place and keep a natural vibrato while the pitch moves means the result stays believable, which matters most on lead vocals that sit exposed in the mix.

## Getting Started

1. Run the Waves installer, sign in with your Waves account, and install Waves Tune Realtime to the default VST3 and AAX plugin folders.
2. Open your DAW, rescan plugins if needed, and insert Waves Tune Realtime on a mono vocal track.
3. Set the plugin to the key and scale of the song, or leave it on chromatic if you are unsure.
4. Arm the track, set a comfortable buffer size in your audio interface settings, and have the singer do a test phrase.
5. Watch the pitch display move toward the target notes and adjust the speed and formant controls until the voice sounds natural.

## Common Tasks

**Tune a vocal live during a take.** Insert the plugin on the vocal track, choose the song key in the scale selector, and set correction speed to a moderate value. The singer monitors through the plugin and hears corrected pitch while recording.

**Fix a flat note after tracking.** Play back the problem phrase, lower the correction speed so the change is gradual, and nudge the target note until the display centers. Small moves usually sound better than large ones.

**Keep a voice from sounding robotic.** Raise the formant control toward neutral, then reduce correction speed and leave some vibrato depth in place. The pitch still lands on the note, but the character of the voice stays intact.

**Match tuning to a specific scale.** Open the scale menu, pick the root note and mode used by the song, and let the plugin snap to those notes only. This avoids correcting toward notes that are outside the key.

## FAQ

### Does Waves Tune Realtime work during recording or only on playback?

It works in both cases. Its low-latency design lets it stay inserted while tracking, and the same settings apply when you play the take back.

### Can I use Waves Tune Realtime on instruments other than vocals?

Yes, though it is designed around the human voice. It will correct pitch on monophonic sources such as a solo violin or a whistle, but the formant controls are voiced for vocal material.

### What plugin formats does it install on Windows?

It installs as VST3, VST, and AAX, so it loads in most 64-bit DAWs on Windows 10 and 11, including Pro Tools, Cubase, Studio One, Reaper, and Ableton Live.

### Does it need an internet connection while I work?

No. The internet connection is only needed for installation and license activation through Waves Central. After that, the plugin runs offline.

## Notes

Waves Tune Realtime is a commercial plugin from Waves Audio. Waves, Waves Tune, and related names are trademarks of Waves Inc. Windows is a trademark of Microsoft Corporation. Feature availability and system behavior may depend on your DAW and plugin version.