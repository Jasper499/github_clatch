<div align="center">

<img src="docs/images/logo.png" alt="TalktoFit" width="260" />

# TalktoFit 3D Exercises

680 exercises in 3D, on a male and a female body, with players for the web, iPhone and Android.

**[Try it in your browser](https://cihataykas.github.io/talktofit-3d-exercises/)**

[![Version](https://img.shields.io/github/v/release/cihataykas/talktofit-3d-exercises?label=version&color=2f6fed)](https://github.com/cihataykas/talktofit-3d-exercises/releases)
[![Release](https://img.shields.io/github/actions/workflow/status/cihataykas/talktofit-3d-exercises/release.yml?branch=main&label=release)](https://github.com/cihataykas/talktofit-3d-exercises/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-1e5a48)](LICENSE)

<img src="docs/images/demo.gif" alt="The web player: showing one muscle, the wrong and the correct form of the bench press, turning the body, changing to the female body, moving through the frames, and opening a squat, a leg press, a lat pulldown and a treadmill run from the list" width="840" />

</div>

Turn the body, slow it down, look at one muscle, or switch between the correct form and two or three common mistakes while it moves. There are no videos: every exercise is a small motion file, about 160 KB, drawn live.

Every movement is [written as code](motions), without videos or motion capture. [PROVENANCE.md](PROVENANCE.md) says where each part comes from. Made for [TalktoFit](https://talktofit.app), a workout app for iPhone.

**Türkçe:** Erkek ve kadın modelde 680 egzersiz, web, iPhone ve Android oynatıcılarıyla. Modeli döndürebilir, yavaşlatabilir, tek bir kası gösterebilir, doğru form ile sık yapılan hata arasında geçebilirsin. Video yoktur, her hareket canlı çizilir.

## Run it

You need Node.js 22 or newer.

```bash
npm install
npm run dev
```

The files take about 300 MB.

## Use it on the web

Copy [`web/src/player`](web/src/player) into your project, install `three`, and put the `data` folder on your server.

```ts
import { ExercisePlayer } from './player'

const player = new ExercisePlayer(canvas, { data: '/data' })
await player.load('barbell-bench-press', 'female', [1, 0.4, 0.4])

player.speed = 0.5
player.select(1)                                      // only the first muscle
player.compare({ id: 'flare', region: 'elbows' })        // show a mistake
player.compare({ id: 'flare', region: 'elbows' }, false) // the same view with good form
player.compare(null)                                   // back to the whole body
```

The numbers in `load` are the `share` of each muscle in [`catalog.json`](data/catalog.json).

## Use it in an iPhone app

Add `https://github.com/cihataykas/talktofit-3d-exercises` as a Swift package, from version 2.0.0. It needs iOS 18. Then add the `data` folder to your app as a folder, so that its structure is kept.

```swift
import ExercisePlayer

let library = ExerciseLibrary(folder: Bundle.main.resourceURL!.appending(path: "data"))
let exercises = try library.exercises()

ExercisePlayer(exercises[0], sex: .female, library: library, theme: .dark)
```

Pass `mistake: exercise.mistakes[0]` to show a mistake, and `wrong: false` for the good form at the same place. `ExercisePlayerView` is the same player for UIKit. [`swift/Example`](swift/Example) is a small app with all exercises: open `Example.xcodeproj` and press Run.

You do not have to ship everything. A clip needs its own file, its rig, its skin and its equipment. [docs/FORMAT.md](docs/FORMAT.md) explains the files.

## Use it in an Android app

It needs Android 12 and OpenGL ES 3, and no 3D library. Download `exercise-player.aar` from the [latest release](https://github.com/cihataykas/talktofit-3d-exercises/releases/latest) into `libs` and add it to your app, which has to use Jetpack Compose. Then copy the `data` folder into `src/main/assets`.

```kotlin
// build.gradle.kts
dependencies { implementation(files("libs/exercise-player.aar")) }
```

```kotlin
val library = ExerciseLibrary(context.assets, "data")
val exercises = library.exercises() // reads a file, so not on the main thread

ExercisePlayer(exercises[0], library, Modifier.fillMaxSize(), sex = ExerciseSex.FEMALE, theme = ExerciseTheme.DARK)
```

`ExercisePlayerView` is the same player without Compose. [`android/example`](android/example) is a small app with all exercises: open the `android` folder in Android Studio and press Run.

The graphics card moves the body, so the processor has little to do. The speed has only been measured in the emulator so far, not on a real phone.

## How it works

```
data/                        the exercises
motions/                     the code that makes the movements
tools/gym3d/                 brings the gym machines into data/equipment
web/src/player/              the web player, only needs three.js
web/src/main.ts              the page with the list
swift/Sources/ExercisePlayer the Swift player, only needs RealityKit
swift/Example/               an example app for iPhone
android/player/              the Android player, only needs OpenGL ES
android/example/             an example app for Android
```

`npm run check` runs the linter, the tests and a production build. The tests play every exercise and every mistake on both bodies. The Swift tests do the same on a Mac, without a simulator:

```bash
xcodebuild test -scheme talktofit-3d-exercises -destination 'platform=macOS,variant=Mac Catalyst' -configuration Release ENABLE_TESTABILITY=YES
```

And the Android tests, also without a device. `connectedDebugAndroidTest` checks the graphics card of a phone or an emulator:

```bash
cd android && ./gradlew :player:testDebugUnitTest
```

On GitHub the Swift and Android tests only try every 20th exercise, so run them on your computer before you open a pull request.

## Versions

Version 2 starts with a new history. All exercises were made again from scratch, and the versions before it were taken down.

Every pull request that is merged into `main` becomes a version by itself: the **Release** workflow works out the number and makes a tag and a [GitHub release](https://github.com/cihataykas/talktofit-3d-exercises/releases). The Swift package and the Android player use the same number. The same workflow puts the web player on [GitHub Pages](https://cihataykas.github.io/talktofit-3d-exercises/).

The number comes from the title of the pull request: `feat: …` raises the middle number, `feat!: …` the first one, and everything else the last one.

## Known limits

- The movements are calculated from key poses, not recorded from a person. Fast lifts look a little soft, and the changes between the steps of a burpee or a get-up a little mechanical.
- In some exercises the body sinks into a pad, the floor or itself by a few centimetres.
- The feet have no toe joint.
- The muscle colours show which muscles work and roughly how hard. They are not measurements.

This is not medical advice.

## Contribute

Read [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE), for the players, the exercises and the body models. Use it for anything, also in a commercial product.

The gym machines and benches (`data/equipment/gym-*`) come from [gym3d](https://github.com/devteamdrew/gym3d), also MIT, by devteamdrew. If you ship them, [their license text](data/equipment/gym3d-LICENSE.txt) has to come along, for example on the licenses page of your app.

The TalktoFit name and logo are not part of the license.

Made by Cihat, [@cihataykas on X](https://x.com/cihataykas).
