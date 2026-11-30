<div align="center">

<img src="docs/images/icon.png" width="128" height="128" alt="Kalino app icon: Nuqta, a golden ink dot with a friendly face">

# Kalino

**Learn Arabic or German on your iPhone, from the first letter to your first real texts.**

A painted, animated world, guided by a little golden ink dot called Nuqta.

![Status: beta on TestFlight](https://img.shields.io/badge/status-beta%20on%20TestFlight-0f9d8a)
![Platform: iPhone, iOS 18+](https://img.shields.io/badge/iPhone-iOS%2018%2B-1f2a44)
![Interface: 6 languages](https://img.shields.io/badge/interface-6%20languages-e8b400)

English · [Deutsch](README.de.md)

</div>

---

## What is Kalino?

Kalino is a language-learning app for iPhone. It teaches **Arabic** and **German**, and it explains everything in your own language: **German, English, French, Turkish, Spanish or Arabic**.

Kalino starts where reading starts. In the Arabic course that means the full alphabet: letter shapes, how letters join, and the small vowel marks. From there, the courses move on to words, everyday sentences and short texts. Each new idea is introduced in a short animated scene, practised in small, varied exercises and brought back for review later.

## Who is it for?

| You speak | You learn |
|---|---|
| German | Arabic |
| Arabic | German |
| English, French, Turkish or Spanish | Arabic or German |

Kalino is made for beginners, both children and adults. You don't need any prior knowledge.

## Features

- **The complete Arabic alphabet.** Every letter, its forms, how letters join and the vowel marks, each explained in an animated scene before you practise it.
- **Step-by-step courses.** After the alphabet, Arabic continues with Stage 1, built from short levels of words and everyday sentences. The German course starts with the first three levels of Stage 1.
- **A painted learning path.** Lessons sit on an illustrated map, one step after another.
- **Varied exercises.** Listening, recognising, reading and sentence-building tasks with instant, friendly feedback.
- **The Library.** Short, graded reading pieces such as notes, chats, dialogues, signs and puzzles. Tap a word to see its meaning and hear it, and keep it as a flashcard.
- **Flashcards.** Cards come back at increasing intervals, and you can adjust them yourself.
- **Characters and short films.** Nuqta and a cast of illustrated characters lead you through the story, with short animated films along the way.
- **Fair motivation.** Player levels, a daily streak and up to three lives that refill over time. Coins are earned only by learning; they can't be bought, and there are no loot boxes.
- **Optional subscription.** The learning path works without it. *Kalino Ultra* adds unlimited lives, unlimited flashcards from the Library, every item in the in-app bazaar and every flashcard mode.
- **Accessible.** VoiceOver labels, Reduce Motion support and a full right-to-left interface in Arabic.

## Screenshots

<p align="center">
  <img src="docs/images/store/en/1-karte.jpg" width="250" alt="Learn Arabic on an animated adventure: the illustrated learning map">
  &nbsp;
  <img src="docs/images/store/en/2-uebung.jpg" width="250" alt="New words with pictures: read the word and pick the matching picture">
  &nbsp;
  <img src="docs/images/store/en/3-alphabet.jpg" width="250" alt="Read Arabic script step by step: find a letter inside a word">
</p>
<p align="center">
  <img src="docs/images/store/en/4-satz.jpg" width="250" alt="Build your first sentences from word tiles">
  &nbsp;
  <img src="docs/images/store/en/5-buch.jpg" width="250" alt="Storybooks that read to you: the Library">
  &nbsp;
  <img src="docs/images/store/en/6-karteikarten.jpg" width="250" alt="Review at the right moment: the flashcard box">
</p>
<p align="center"><sub>English interface, course “Arabic for English speakers”</sub></p>

<p align="center">
  <img src="docs/images/explanation.gif" width="220" alt="Animated explanation: Nuqta turns an empty curve into the Arabic letter baa">
</p>
<p align="center"><em>Animated explanation in motion</em></p>

## Privacy

- **No account, no tracking, no analytics, no ads and no server of our own.**
- Your progress stays on your iPhone. If you use iCloud, a copy is kept in your **private** iCloud database so it can move with you to a new device. We can't see it.
- Purchases run through the App Store. The app only learns whether a subscription is active.

Full details: **[Privacy policy](https://mosaik114.github.io/loratu-rechtliches/datenschutz.html)** (in German)

## Status

Kalino is **not on the App Store yet**. Version 1.0 is being prepared, and the beta runs on **TestFlight**.

Requires an iPhone with iOS 18 or later.

## Under the hood

Kalino is a native iPhone app written in Swift and SwiftUI. Learning progress is stored with SwiftData and synced via CloudKit; purchases use StoreKit 2. The world and the characters are drawn in code, and the lesson content is kept separate from the app code, so a new language pair is new content rather than new code.

## Legal

- [Privacy policy](https://mosaik114.github.io/loratu-rechtliches/datenschutz.html)
- [Legal notice (Impressum)](https://mein.online-impressum.de/kalino/)

---

<sub>© 2026 Nerway Brothers. All rights reserved. This repository presents the app; the source code is private. No part of it may be copied or redistributed without permission.</sub>
