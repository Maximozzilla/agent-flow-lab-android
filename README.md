# NoPop Agent Flow Lab (Android)

Learn how AI-agent workflows are built: chain input, summarise, decide, transform and output steps, run an offline simulation, and export your flow as JSON. No account, no API key.

## The NoPop promise

> **No ads. No popups. Just play.**
> AD-FREE GAMES AND APPS

NoPop games and apps are **free and ad-free** — no ad banners, no popups
in the middle of your game, no accounts, no lives, no energy timers, and
no network needed. They work fully **offline** and never interrupt you to
sell you something. Agent Flow Lab is part of the NoPop family of ad-free games
and apps; every NoPop title keeps this promise.

## Features

- **Three starter templates** (inbox helper, meeting-notes tidy-up, support triage) plus a blank canvas.
- **Seven step types**: Input, Summarise, Keywords, Decide, Transform, Tool call and Output — add, reorder, duplicate, edit or delete steps.
- **Offline simulation, clearly labelled**: steps use simple on-device text rules. There is no real AI model, no account and no API key, and nothing leaves your phone.
- **Flow validation** warns about missing inputs/outputs before you run; the run shows each step's result in order.
- **Export, copy, download and import JSON** so you can rebuild your design in a real automation tool later. Your flow saves automatically.

## How to use it

1. Pick a template or build your own flow, then edit each step's label and setting.
2. Type some sample input text and tap Run simulation to watch each step transform it.
3. Export the JSON to keep or share your flow design.

## Build

Requires JDK 17 and Android SDK build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh
```

This produces `build/AgentFlowLab-v1.0.apk`.

## Install

[⬇ Download AgentFlowLab-v1.0.apk](https://github.com/maximozzilla/agent-flow-lab-android/releases/download/v1.0/AgentFlowLab-v1.0.apk)
on your phone and open it. Android may ask you to allow installs from your
browser once. New games and apps are added daily at
[maximozzilla.github.io/nopop](https://maximozzilla.github.io/nopop/).

NoPop by Maximozzilla.
