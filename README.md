<div align="center">

<img src="docs/images/icon.png" width="112" height="112" alt="Kalino app icon">

# Kalino

Learn Arabic or German on your iPhone with short animated lessons.

English · [Deutsch](README.de.md)

</div>

<img src="docs/images/banner/learn-en.jpg" alt="Three screens from Kalino: the illustrated learning map, a word exercise with pictures, and finding a letter inside an Arabic word">

Kalino teaches Arabic and German to beginners, children and adults alike. The explanations are written in your own language; you can choose from German, English, French, Turkish, Spanish and Arabic. German speakers learn Arabic, Arabic speakers learn German, and speakers of the other four languages can choose either.

The lessons take place in a painted world. Your guide is Nuqta, a small golden ink dot who can split into two or three dots. That is how he shows what the dots do in Arabic letters.

## How the lessons work

The Arabic course begins with the alphabet: all 28 letters, how they join, the vowel marks and pronunciation. After that come words, short everyday conversations and simple grammar. The German course starts directly with words and sentences.

Every new letter or topic is introduced in a short animated scene. Small exercises follow: listening, reading, matching words to pictures and building sentences from word tiles. A narrator lets you hear how the words and sentences sound.

The lessons sit on an illustrated map that grows as you learn. The sky above it follows the real sun and shows the current phase of the moon.

<p align="center"><img src="docs/images/explanation.gif" width="220" alt="Animated scene: Nuqta turns an empty curve into the Arabic letter baa"></p>

## Sentences, books and flashcards

<img src="docs/images/banner/read-en.jpg" alt="Three more screens: building a sentence from word tiles, an illustrated book in the library, and the flashcard box">

Once you know your first words, you build whole sentences from word tiles. The library holds illustrated books you read scene by scene. They can be read aloud, every sentence has a translation, and tapping a word shows its meaning, pronunciation and forms. Words you want to keep become flashcards with one tap. Flashcards use spaced repetition, so each card comes back when it is due.

## Ads, rewards and purchases

There are no ads and no music, only quiet sounds and the narrator's voice. Kalino doesn't send nagging notifications.

You level up, keep a daily streak and collect learning coins. Coins cannot be bought; you spend them in the bazaar to dress up Nuqta, and nothing there is left to chance. In graded exercises you have up to three lives, and one comes back every two hours.

When Kalino is first opened, it asks whether a child or an adult is learning. Children never see subscription offers, and purchases are behind a parental gate.

The alphabet, the courses and the library are free. The optional subscription, **Kalino Ultra**, adds unlimited lives, unlimited flashcards from the library (up to 20 at a time without it), every study mode in free flashcard practice, custom review intervals and every item in the bazaar.

## Accessibility

Kalino supports VoiceOver and Reduce Motion. With Arabic as the app language, the whole interface runs right to left.

## Privacy

Kalino has no account, no tracking, no analytics and no server of its own. Your progress stays on your iPhone, and if you use iCloud, a copy is kept in your private iCloud database so you can move to a new device. We cannot see it. Purchases are handled by the App Store, and Kalino never sees your payment details.

The full [privacy policy](https://mosaik114.github.io/loratu-rechtliches/datenschutz.html) is in German.

## Status

Kalino is in beta on TestFlight. The App Store release is being prepared. The app is made for iPhone.

## Technical notes

Kalino is a native app written in Swift and SwiftUI. Progress is stored with SwiftData and synced through CloudKit, and purchases use StoreKit 2. The world and its characters are drawn in code. Lesson content is kept apart from the app code, so adding a language pair is mostly a matter of content, not code.

This repository holds only this page and its images. The source code is private.

## Contact and legal

Contact details are in the [legal notice (Impressum)](https://mein.online-impressum.de/kalino/).

<sub>© 2026 Nerway Brothers. All rights reserved.</sub>
