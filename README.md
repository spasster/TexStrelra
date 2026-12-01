# TexStrelra

Android app skeleton (Java) made for a Tele2 case at a Technostrelka-style competition. The original README says only "case from tele2".

The repo holds the default Android Studio "Basic Activity" template: one activity, two fragments (`FirstFragment`, `SecondFragment`) connected through a navigation graph. No case-specific logic was added.

A related project from the same time is [TexStrela2024](https://github.com/spasster/TexStrela2024), a Django photo gallery.

## Tech stack

- Java, Android (`minSdk 26`, `targetSdk 33`)
- AndroidX AppCompat, Material Components, ConstraintLayout, Navigation
- Gradle

## Getting started

Open the project in Android Studio, let Gradle sync, run the `app` module on an emulator or device.

## Structure

```
app/src/main/java/com/example/texstrelra/   MainActivity, FirstFragment, SecondFragment
app/src/main/res/                           layouts, navigation graph, themes
```
