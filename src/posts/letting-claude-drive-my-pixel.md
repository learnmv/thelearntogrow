---
title: Letting Claude drive my Pixel 7
date: 2026-12-09
description: I have an offline AI chat app running on my Pixel 7. Today I tried something different and let Claude control the phone itself over USB.
---

## Pixel Chat: an AI that runs on my phone

In November I built Pixel Chat with Claude. It's an Android chat app that runs Google's Gemma 4 E2B model entirely on my Pixel 7, with no internet connection needed.

- **Built with:** Kotlin and Jetpack Compose, with LiteRT-LM running the model.
- **Speed:** it loads in under 20 seconds and writes about 15 tokens per second.
- **Photos:** it can answer questions about pictures. It read a receipt correctly in 16 seconds.

We tried adding web search at one point, then took it out. The whole point is that it works offline.

## Today: Claude drives the phone

Today we didn't write any code. Instead, I wanted to see what Claude could do with the phone itself, connected over USB through Android's debugging tool, `adb`.

**Connecting.** Claude picked the project back up from its notes, moved into the project folder and found the phone right away.

**Taking a selfie.** I asked for a selfie. Claude opened the front camera, pressed the shutter and sent me the photo. I wasn't in it. The phone was propped on my desk, facing an empty chair.

**Trying again.** On the second try, one of the camera app's tips popped up over the shutter button, and no photo was taken. Claude took a screenshot, saw what had happened, closed the tip and tried again. The chair was still empty, but the recovery was the interesting part.

**Checking the hardware.** Claude also read out the phone's specs: a Tensor G2 chip, 8 GB of memory, 93 GB of free storage and Android 16. The battery still holds about 89% of its original capacity.

## What I learned

- **Claude can drive a phone well over USB.** It can open apps, tap buttons and take screenshots. The one thing it can't do is get past the lock screen.
- **Small pop-ups break automation.** A single tip blocked the camera, so checking the screen after each step matters.
- **Memory is the real limit for AI on this phone.** Only about 0.9 GB of the 8 GB was free when we checked, and that's what decides which models can run.

## What's next

Voice. The plan is to let me talk to Pixel Chat and hear it answer, all offline on the phone.
