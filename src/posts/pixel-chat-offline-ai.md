---
title: "I Put an AI Chatbot on My Pixel 7, and It Works Without the Internet"
date: 2026-12-09
description: "Most AI chat apps send what you type to a company's servers. I wanted one that kept everything on my phone."
---

Most AI chat apps send what you type to a company's servers. I wanted one that kept everything on my phone.

So I built **Pixel Chat** with Claude. It's an Android app that runs Google's Gemma 4 model directly on my Pixel 7, with no account, API key or internet connection. It can hold a conversation, understand photos, and help me install or remove apps.

We built five versions in one day, November 30, 2026. Here's how it works, what went wrong, and where it still falls short.

## First, I didn't train a model

Training teaches a model from huge amounts of data. Google had already done that, and I used the finished model without fine-tuning it.

My project was the next step: getting the model to run on a phone, then building a useful app around it.

## What I used

| Part | Choice |
|---|---|
| **Phone** | Pixel 7, Tensor G2, 8 GB memory, Android 16 |
| **Model** | Gemma 4 E2B, about 2.6 GB |
| **AI engine** | LiteRT-LM, Google's library for running models on devices |
| **App** | Kotlin and Jetpack Compose |

I had a head start. I'd already built an AI notes app for my Galaxy Tab S6 Lite with the same model, so we reused its build setup. On the Pixel, Gemma ran about five times faster.

## How it works

1. I type a message or attach a photo.
2. The app checks whether I'm asking to install or remove an app.
3. If not, the message goes to Gemma on the phone.
4. The answer appears as Gemma writes it.
5. The chat is saved in the app's private storage.

Gemma runs on the phone's graphics processor (GPU) when possible. If that fails, the app falls back to the main processor (CPU). Simplified, the code looks like this:

```kotlin
for ((name, backend) in listOf("GPU" to Backend.GPU(), "CPU" to Backend.CPU())) {
    // Try to start Gemma. If it works, stop here.
}
```

Starting the engine is slow, so the app does it once and keeps it ready.

## Five versions in one day

### Version 0.1: A working chat

The first version had the basics: live replies, a stop button, follow-up questions, saved chats, and light and dark modes.

Gemma loaded in under 20 seconds and wrote about 15 tokens per second. (A token is a word or part of a word.) A long trip plan took 36 seconds.

<figure class="shots shots-one">
<img src="/images/pixel-chat/chat-streaming.webp" width="720" height="1470" loading="lazy" alt="Pixel Chat on the Pixel 7: the question Plan a 3-day trip to Chicago, with a half-written itinerary and a stop button">
<figcaption>A reply partway through. The text appears as Gemma writes it, and the square button stops it.</figcaption>
</figure>

### Version 0.2: Web search

Gemma doesn't know about recent events, so we added search. Gemma decided when it was needed. A hidden browser then read the search results and the top two pages, and Gemma answered with sources.

It worked, but it had two problems:

- **Speed:** a search answer took about 34 seconds, compared with about 8 without one.
- **Space:** web pages could overfill the amount of text Gemma can handle at once.

### Version 0.3: Managing apps

Next, I wanted to type "install Duolingo" and have the app help.

Simple commands are caught by pattern matching, which is instant. For something looser, like "can you get me the Spotify app," Gemma decides whether I want to install an app, remove one, or just chat.

Android doesn't let an ordinary app install or remove others silently. Pixel Chat opens the right screen, and I make the final tap. For built-in apps like Chrome, it opens the settings page where I can disable them.

<figure class="shots">
<img src="/images/pixel-chat/install-chat.webp" width="720" height="1100" loading="lazy" alt="Pixel Chat after the message Install Duolingo, saying it opened the Play Store">
<img src="/images/pixel-chat/install-play-store.webp" width="720" height="1100" loading="lazy" alt="The Play Store search for Duolingo, showing its Install button">
<figcaption>Asking for Duolingo (left) opens its Play Store search (right). The last tap on Install is mine.</figcaption>
</figure>

### Version 0.4: Taking web search out

Then I removed web search to keep the app fully offline.

That let us remove Android's internet permission as well, so the app can't go online by itself. The overfilling problem went away too.

### Version 0.5: Photos

Finally, we added photos from the camera or gallery. Gemma 4 E2B already understands images, so we didn't need a second model:

```kotlin
Contents.of(Content.ImageBytes(image.readBytes()), Content.Text(text))
```

The app shrinks each photo to 1024 pixels and keeps it in private storage. Deleting a chat deletes its photos. The app doesn't need camera or storage permission, because Android's own camera app and photo picker hand the picture over.

I tested it with a receipt. In **16.2 seconds**, it correctly read the store, date, total and all five items. I asked which item cost the most, and it answered in **5.4 seconds**.

<figure class="shots">
<img src="/images/pixel-chat/receipt-photo.webp" width="720" height="1470" loading="lazy" alt="Pixel Chat with a photo of a sample grocery receipt and the question What does this receipt say?">
<img src="/images/pixel-chat/receipt-answer.webp" width="720" height="1470" loading="lazy" alt="Gemma’s answer listing the store, date, five items, tax and total, finished in 14.3 seconds">
<figcaption>A later run with a made-up sample receipt. This one took 14.3 seconds, and every line is right.</figcaption>
</figure>

## The results

| Test on the Pixel 7 | Result |
|---|---|
| Loading the model | Under 20 seconds |
| Writing speed | About 15 tokens per second |
| Long trip plan | 36 seconds |
| Reading a receipt | 16.2 seconds |
| Follow-up about the receipt | 5.4 seconds |

## The limitations

**Accuracy**
- Gemma 4 E2B is a small model and can state wrong things confidently. I wouldn't rely on it for medical, legal or financial answers.
- Without web search, it only knows what it learned in training.

**Memory**
- The phone has 8 GB, but only about 0.9 GB was available when we checked later. Much larger models won't fit.
- Very long chats may exceed what Gemma can handle.
- When I reopen an old chat, Gemma knows I shared a photo but can't see it anymore.

**Features**
- It accepts one photo per message, and tiny print may be hard to read.
- There's no voice yet.

**Setup**
- I have to install the app and copy the model from a computer.
- Uninstalling the app deletes the model, so I'd have to copy it again.

**Testing**
- I've tried it on one Pixel 7 and tested photos mainly with one receipt.
- I haven't measured battery use or heat.

## What I learned

**Small models can be useful.** This one won't replace the largest AI models, but it can draft a note, explain an idea or read a receipt.

**Not everything needs AI.** Pattern matching handles "install Duolingo" faster than a model can.

**Permissions make privacy real.** Saying an app is private is one thing. Removing its internet access is much stronger.

**Removing a feature can be progress.** Web search took real work to build, but the app became simpler and more private without it.

## What's next

I'd like to try voice. LiteRT-LM supports audio input, so I may be able to speak to Pixel Chat and hear it answer, still offline.

The AI in my pocket isn't the most powerful one available. But it's private, it's mine to change, and it works without a signal.
