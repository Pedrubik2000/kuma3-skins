# kuma3 Skins

**No longer maintained (December 2026).** This repository is archived: the last release keeps working, but it gets no updates.

Different review screens for [kuma3](https://github.com/Pedrubik2000/kuma3-anki-app) (my AnkiDroid build with
FSRS-7 + RWKV) on Android. The skins show and answer kuma3's own cards through its content provider. Scheduling,
sync and the collection stay in kuma3.

The app ships with the **Anki** skin (kuma3's own look). Every other skin is downloaded in the app (**Get more
skins**) from the [kuma3 Skins catalog](https://github.com/Pedrubik2000/kuma3-skins-catalog): Onigiri, Flashcolor,
Anki XP, Anki Hunger, Anki Joker. A skin you don't like is removed with ✕ in the picker.

All skins share one progress note in the collection, so level, XP and streak are the same in every skin and on
every device. They work with an 8BitDo Micro gamepad too.

Build: `./gradlew assembleDebug` (JDK 17). Open a page in a browser to try it with example data.
Unofficial personal project, not affiliated with Anki, AnkiDroid, Onigiri, Fear & Hunger or Balatro.
