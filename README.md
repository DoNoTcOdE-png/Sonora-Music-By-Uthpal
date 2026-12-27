<div align="center">

<img src="assets/ic_launcher-playstore.png" width="108" alt="SONORA app icon">

# SONORA

**An Android music player for discovering songs, shaping your sound and listening together.**

Maintained by [Uthpal Acharjee](https://github.com/DoNoTcOdE-png)

[Releases](https://github.com/DoNoTcOdE-png/Sonora-Music-By-Uthpal/releases) · [Builds](https://github.com/DoNoTcOdE-png/Sonora-Music-By-Uthpal/actions/workflows/sonora-android.yml) · [Report a bug](https://github.com/DoNoTcOdE-png/Sonora-Music-By-Uthpal/issues) · [License](LICENSE)

</div>

SONORA brings YouTube Music discovery, a personal library and an adjustable audio player into one Android app. Start with a recommendation, queue an album, follow the lyrics, or save a playlist for a trip. When you change headphones, you can switch equalizer profiles without rebuilding your queue.

SONORA is an independent project based on [Metrolist](https://github.com/MetrolistGroup/Metrolist). It is unaffiliated with Google or YouTube. Online features depend on the services that supply the music, metadata and lyrics. Availability can vary by account, region and build.

> **Looking for the APK?** Check [Releases](https://github.com/DoNoTcOdE-png/Sonora-Music-By-Uthpal/releases) for a published Android package. A source archive contains the project files and cannot be installed as an app. If no APK is attached, see [Get SONORA](#get-sonora).

## Contents

- [First five minutes](#first-five-minutes)
- [Discovery and library](#discovery-and-library)
- [Playback and audio](#playback-and-audio)
- [Lyrics and recognition](#lyrics-and-recognition)
- [Listen Together](#listen-together)
- [Offline listening and backups](#offline-listening-and-backups)
- [Get SONORA](#get-sonora)
- [Permissions and privacy](#permissions-and-privacy)
- [Build from source](#build-from-source)
- [GitHub Actions and signing](#github-actions-and-signing)
- [Project structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [Testing and contributing](#testing-and-contributing)
- [Credits and license](#credits-and-license)

## First five minutes

1. **Find a track you know well.** Search for its title and artist. Choose the recording you recognize so you can hear the effect of later audio adjustments.
2. **Try background playback.** Start the track, lock your phone and test pause and resume from the media controls.
3. **Build a short queue.** Add two more songs. Put one at the top of the queue and the other at the bottom. Open the queue to check the order.
4. **Make a shortcut.** Open the menu for a favorite item and choose **Pin to Speed dial** where available. Return to Home to find it again.
5. **Set up your sound.** Start with a flat equalizer. Change one setting at a time, then compare the same passage at a similar volume.
6. **Personalize Home.** Connect a supported account if you want account-based recommendations and library features. Search and playback availability can differ between signed-in and signed-out sessions.

Menu names can vary by language and build. This guide focuses on Android. The repository also contains desktop and iOS code, and feature support differs across platforms.

## Discovery and library

| What you want to do | Where to start |
| --- | --- |
| Find something familiar | Use Speed dial for pinned items and frequent listening. |
| Explore a new artist | Search for the artist, open their page and browse releases. |
| Keep a collection | Save songs, albums and playlists to your library. |
| Plan a listening session | Add tracks to the queue and rearrange them before playback. |
| Revisit a session | Check listening history or enable queue restoration on startup. |
| Move a playlist | Look for the import options available in your build. Review matched tracks before keeping the result. |
| Reach the player quickly | Open the Android widget picker and look for SONORA. |

### Queue or playlist?

Use the **queue** for what you want to hear next. Use a **playlist** for a collection you want to open again. For example, add a few requests to tonight’s queue while keeping the original road-trip playlist intact.

- **Shuffle** changes the order in which tracks play.
- **Repeat one** loops the current track. **Repeat queue** starts the queue again when it ends.
- **Prevent duplicate tracks in queue** helps when you add songs from overlapping playlists. Turn it off if you want a track to appear twice.
- **Restore queue on startup** brings back the previous queue. A remote track can still become unavailable between sessions.
- **Sleep timer** stops playback after the selected interval. Check the remaining time before starting a longer session.

### Personalization and widgets

Explore the appearance and player settings for available themes, artwork colors and layout choices. Try them with both bright and dark album covers to check text contrast. The Android project includes music, expressive, playlist, turntable and recognition widgets. Your launcher controls the available widget sizes.

## Playback and audio

### Choose a starting point

These are suggested settings you can apply manually.

| Listening situation | Suggested setup | Why |
| --- | --- | --- |
| Full albums or live concerts | Crossfade off, skip silence off | Preserves intentional pauses and transitions. |
| A mixed playlist | Short crossfade, normalization on | Softens transitions and reduces large volume changes. |
| Limited mobile data | Lower streaming quality, prepare offline tracks on Wi-Fi | Reduces the need to stream while traveling. |
| Headphones with heavy bass | Start flat, then gently reduce low frequencies | Makes it easier to hear vocals without boosting every other band. |
| Learning a difficult passage | Reduce tempo and leave pitch unchanged | Slows the passage while keeping its original key. |
| Bedtime | Set a sleep timer and check repeat mode | Keeps the queue from playing all night. |

### Equalizer, preamp and profiles

SONORA includes a shared audio processing engine with equalizer profiles and AutoEQ import support. Available controls depend on the playback path. The project documents band adjustments from −30 to +30 dB and a separate preamp from −12 to +12 dB. Those figures describe the control limits.

1. Save a flat reference profile.
2. Give each custom profile a useful name, such as **Desk speakers** or **Travel earbuds**.
3. Make small adjustments. If you boost several bands, lower the preamp to leave headroom.
4. Compare the profile with the flat reference. If the sound turns harsh or distorted, reduce the boosts.
5. If a system equalizer is active, temporarily disable one of the two processors to hear which one is changing the sound.

**Audio quality** selects among available source options. **Normalization** changes perceived level across tracks. **Equalization** changes the balance between frequencies. Selecting a higher quality setting cannot restore detail absent from the source recording.

### Transitions and timing

- **Crossfade** overlaps the end of one song with the beginning of the next. Adjust its duration to suit the playlist. Use the gapless-album exception where available.
- **Skip silence** shortens quiet passages. Leave it off for ambient music, recordings with dramatic pauses and live sets.
- **Tempo** changes how quickly the song plays. **Pitch** changes its musical key in semitones.
- **Automatic advance after playback errors** is off by default in the shared playback policy. When enabled, the player limits repeated skips. A network outage may still pause the queue so you can retry.

For implementation details, see [Audio processing](docs/audio-processing.md) and [Playback errors and timers](docs/playback.md).

## Lyrics and recognition

Open the lyrics panel from the player. When timing data is available, lyrics follow the current playback position. Enable the preference for word-synced lyrics if you want individual words highlighted on supported tracks.

If the words drift out of sync, compare the track duration and version. A studio recording, a remaster and a live performance can have the same title and different timing. Some tracks have only plain text or no available lyrics.

**Music recognition** helps identify music playing around you. Start recognition from the app or its Android widget, grant microphone access when prompted and let it listen to a clear section. If the result looks wrong, try again away from conversation or background noise. Review or clear recognition history from the available history controls.

## Listen Together

Listen Together lets a host and guests use a shared listening room. Each device still needs working playback access for the selected content.

1. Open **Listen Together** and create a room, or join an existing one with the invitation details.
2. Share the invitation privately with the people you want in the session.
3. Start with a track everyone can play. Check that each device follows the host.
4. Use the room queue for requests. If a guest cannot add a track, check the queue lock and room permissions.
5. If only one person loses audio, check that device’s connection and whether the track plays outside the room before changing the shared queue.

When reporting a room issue, include the host and guest app versions, the action that triggered the problem and whether the queue or audio fell out of sync. Remove invitations and private identifiers from logs. See the [protocol notes](docs/listen-together.md).

## Offline listening and backups

| Storage type | What it does | What to remember |
| --- | --- | --- |
| Playback cache | Reuses audio already fetched during playback | Entries can be cleared or evicted. |
| Offline download | Keeps a completed track available for offline playback | Check the completion status before disconnecting. |
| Library entry | Remembers a saved track, album or playlist | Saving an item alone does not guarantee offline audio. |
| Backup | Preserves the data included by the selected export | Check the export options before assuming media or account data is included. |

### Before a trip

Choose music you have permission to store offline. Use **Make available for offline playback** where offered and wait for downloads to complete. Turn on airplane mode, open the offline collection and test several tracks, including one near the end of a playlist. Reconnect if any are incomplete.

### Before changing phones or builds

1. Open **Backup & import** and create a backup.
2. Review what the export includes. Treat a backup marked sensitive as private.
3. Copy it outside the app’s storage and confirm you can find the file.
4. On the destination device, back up any existing library before restoring.
5. Restore the file, check playlists and settings, then reconnect accounts and download missing media as needed.

Keep the original installation until you have checked the restored library. Automatic backups are useful only if the destination remains accessible after a reinstall. See [Audio cache and downloads](docs/audio-cache.md).

## Get SONORA

### Android builds

SONORA requires Android 7.0 (API 24) or later. Device architecture, available system services and the specific APK also affect compatibility.

| Build | Application ID | APK produced by the SONORA workflow |
| --- | --- | --- |
| Testing | `com.uthpal.sonora.music.debug` | `SONORA-testing.apk` |
| Release | `com.uthpal.sonora.music` | `SONORA-release.apk` |

The two application IDs allow testing and release builds to coexist. Android gives each app separate storage. Switching from testing to release can therefore look like a fresh installation even on the same phone.

### Install a published APK

1. Open [Releases](https://github.com/DoNoTcOdE-png/Sonora-Music-By-Uthpal/releases) and read the notes for the build you want.
2. If an APK is available, download it from the release assets. Check the filename and any published verification information.
3. Open the APK using your browser or file manager. If Android asks for installation permission, grant it only to the app opening this package. You can turn it off again afterward.
4. Review the installer prompt and install. Open SONORA and test playback before importing a large library.

### Update an existing installation

Use the same application ID, a compatible signing certificate and a suitable version code. A locally signed debug APK may conflict with a workflow-signed testing APK even when their filenames look similar.

If the installer reports a conflict, back up your library first. Check which build you have installed and compare the signing information before uninstalling anything. Uninstalling can erase private app data.

## Permissions and privacy

The [Android manifest](androidApp/src/main/AndroidManifest.xml) includes permissions for several optional features. Android versions differ in how they group and present these requests.

| Capability | Why it may be used |
| --- | --- |
| Internet and connection status | Search, streaming, artwork, lyrics and online account features. |
| Media playback and foreground services | Continue playback when the screen is off and perform active background work. |
| Notifications | Show playback controls and status updates where supported. |
| Microphone | Identify nearby music when you start recognition. |
| Bluetooth and local network | Interact with supported audio devices and discover nearby playback targets. |
| Media projection | Support capture-based features when you approve a system capture session. |
| Install packages | Let Android handle an APK installation initiated through the app. |

Review grants under **Android Settings → Apps → SONORA → Permissions**. Some special permissions have their own settings pages. You can decline optional access and revisit it when you use the related feature.

Online requests may send search terms, track identifiers and account-related information to the services involved. Review the relevant service terms before signing in. Keep account cookies, session tokens, private room links, backups and signing material out of public reports.

## Build from source

The following steps cover an Android debug build with the checked-in Gradle wrapper. The Android module is named `androidApp`. Run commands from the directory containing `gradlew` and `settings.gradle.kts`.

### Toolchain

| Component | Project configuration |
| --- | --- |
| Java | Eclipse Temurin 25.0.5.1+2 or a newer Java 25 update, Adoptium vendor |
| Gradle | 9.9.3 via the wrapper |
| Kotlin | 2.5.0 |
| Android Gradle Plugin | 9.5.3 |
| Android SDK | Compile 37.2, target 37, minimum 24 |
| Android SDK setup script | Platforms 35 and 37.2, Build Tools 36.0.0 and platform-tools |
| Android NDK | 30.0.16248370 |

The project uses Java 25 to run the build while targeting Java 21 bytecode. Check [development setup](docs/development.md), the [version catalog](gradle/libs.versions.toml) and [Android build configuration](androidApp/build.gradle.kts) if building a different revision.

### 1. Clone with submodules

```sh
git clone --recurse-submodules https://github.com/DoNoTcOdE-png/Sonora-Music-By-Uthpal.git
cd Sonora-Music-By-Uthpal
git submodule status --recursive
```

For an existing checkout, initialize the recorded dependencies after switching branches or pulling changes.

```sh
git submodule sync --recursive
git submodule update --init --recursive
```

The [submodule configuration](.gitmodules) references MetroProto and the Opus source. A source ZIP may omit their contents. Investigate missing native or protocol sources before changing Gradle versions.

### 2. Windows with VS Code and PowerShell

Install Git, the required Temurin JDK and Android SDK command-line tools. Install the SDK packages listed above. Set `JAVA_HOME` to the JDK directory. If your SDK is installed somewhere else, change the first line below.

```powershell
$env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"
$env:Path = "$env:JAVA_HOME\bin;$env:ANDROID_HOME\platform-tools;$env:Path"

java -version
Test-Path "$env:ANDROID_HOME\platform-tools\adb.exe"
.\gradlew.bat --version
.\gradlew.bat :androidApp:assembleDebug --max-workers=2 --no-parallel --no-configuration-cache
```

These environment changes apply to the current PowerShell session. If the SDK check returns `False`, locate the actual SDK directory or install platform-tools. A machine-specific `local.properties` can also point Gradle to the SDK. Keep this file out of version control.

### 3. Linux or macOS

Review [scripts/deps.sh](scripts/deps.sh) before running it. It can install tooling, replace the SDK’s command-line tools, edit `local.properties` and automatically answer SDK installation prompts. If your tools are already configured, skip the setup script.

```sh
java -version
# Optional setup for a new environment
bash scripts/deps.sh

chmod +x gradlew
./gradlew --version
./gradlew :androidApp:assembleDebug --max-workers=2 --no-parallel --no-configuration-cache
```

### 4. Find and install the debug build

Look in [the Android module](androidApp/) under `build/outputs/apk/debug/`. On Windows, list the generated APKs and connected devices with these commands.

```powershell
Get-ChildItem .\androidApp\build\outputs\apk\debug\*.apk
adb devices
```

Enable USB debugging on your own test device and approve the computer when prompted. Replace both example values below with the device serial and APK path from the previous step.

```powershell
adb -s "DEVICE_SERIAL" install -r "FULL_PATH_TO_APK"
```

Using a serial avoids ambiguity when an emulator and a physical phone are connected. The `-r` option requests an update while retaining data where Android permits it.

### Working on a lower-memory computer

Start with the Android module alone. Close unused emulators and use a physical device when possible. If memory is tight, switch to `--max-workers=1` and keep `--no-parallel`. The project already allocates up to 4 GB of heap to Gradle. Lowering the heap too far can cause compilation failures. Avoid routine clean builds so Gradle can reuse previous work.

## GitHub Actions and signing

The [SONORA Android Build workflow](.github/workflows/sonora-android.yml) is manually dispatched on `main`.

> **Build setup note:** At revision `7d0ba94`, the Java setup step reads `gradle/gradle-daemon-jvm.properties`, which is absent from the checked-in Gradle directory. A clean workflow run can stop before compilation. Restore the intended toolchain file with a matching JDK archive checksum or update the setup step to use the required Temurin version before relying on this workflow.

Once the prerequisites are configured, a maintainer can run the workflow as follows.

1. Open [SONORA Android Build](https://github.com/DoNoTcOdE-png/Sonora-Music-By-Uthpal/actions/workflows/sonora-android.yml) and choose **Run workflow** on `main`.
2. Leave **Build optimized release APK** unchecked for testing. Select it for the release variant.
3. Review the checkout, Java, SDK and Gradle steps. The workflow computes a version code from the run number.
4. Check the signing step. It verifies the signer count, certificate fingerprint, application ID and version code. Release builds are also checked for the debuggable flag.
5. Open the successful run and download the **SONORA-Android** artifact. Extract the archive to find the APK. Publishing a GitHub Release is a separate step.

### Signing identity

The workflow expects a private key in the Actions secret `SONORA_TEST_KEY_B64` and a matching public certificate. Both testing and release paths currently use that secret. The workflow pins this certificate SHA-256 fingerprint.

```text
f3763dff80dce041eeff1b1c37c7a6e91bb0e44d673adb16c47c87f71ce45b22
```

To inspect an APK from that workflow, use the Android SDK Build Tools version of `apksigner`. Substitute the actual filename if needed.

```sh
apksigner verify --verbose --print-certs SONORA-release.apk
```

Compare the reported signer certificate SHA-256 digest with the workflow for the revision you trust. A local debug build normally has its own certificate. Fork maintainers should use their own signing identity and update the associated public certificate and verification checks together. Never commit private keys, passwords or Base64-encoded key material.

## Project structure

| Path | Responsibility |
| --- | --- |
| [androidApp](androidApp/) | Android application, platform services, widgets and APK configuration. |
| [shared](shared/) | Kotlin Multiplatform code for the UI, library, playback, networking, settings and storage. |
| [desktopApp](desktopApp/) | Desktop entry points and platform integrations. |
| [iosApp](iosApp/) | Apple platform application code. |
| [listenTogetherProto](listenTogetherProto/) | JVM protocol generation for shared listening rooms. |
| [opusDecoder](opusDecoder/) | Native Opus decoder integration. |
| [gradle](gradle/) | Wrapper files and dependency versions. |
| [scripts](scripts/) | Development setup and automation helpers. |
| [docs](docs/) | Architecture notes, build guidance and troubleshooting references. |
| [.github/workflows](.github/workflows/) | Automated checks, packaging and distribution workflows. |

Some namespaces, directories and build identifiers retain upstream names. For Android installation and update compatibility, check the variant’s application ID and signer.

## Troubleshooting

<details>
<summary><strong>Search works, but playback stays at 0:00</strong></summary>

Try a second track from another album. Check whether offline mode is enabled, then compare Wi-Fi and mobile data. If downloaded audio plays but online tracks fail, record the exact error and whether the problem affects signed-in and signed-out playback. Search results and playable streams come from separate requests.

</details>

<details>
<summary><strong>Playback stops after locking the screen</strong></summary>

Check whether a sleep timer is active. Test with a downloaded track to isolate network problems. Review background activity and battery restrictions for SONORA, then test one change at a time. On devices with additional power management, check the manufacturer’s app-specific settings.

</details>

<details>
<summary><strong>Lyrics are missing or belong to another recording</strong></summary>

Check the artist, duration and release. Try the album version instead of a live recording. Compare with another track to distinguish a missing lyric entry from a provider connection problem.

</details>

<details>
<summary><strong>The app opens with an empty library after an update</strong></summary>

Check whether you opened the testing or release app. Look for the other installation before clearing any data. Confirm the active account, then check your backup and restore options.

</details>

<details>
<summary><strong>Gradle cannot locate the SDK or Java toolchain</strong></summary>

Run the wrapper’s version command and check the JVM vendor and version. Verify the SDK path points to the SDK root. Confirm the requested platform and NDK are installed. If you changed Java, stop old Gradle daemons with <code>.\gradlew.bat --stop</code> on Windows or <code>./gradlew --stop</code> on Linux and macOS.

</details>

<details>
<summary><strong>The Android workflow fails before Gradle starts</strong></summary>

Expand the first failed step. For a missing JVM properties file, see the build setup note above. For a checkout error, inspect the failing submodule. For a signing error, check that the configured key matches the pinned certificate without printing the secret.

</details>

## Testing and contributing

Before opening a [new issue](https://github.com/DoNoTcOdE-png/Sonora-Music-By-Uthpal/issues/new), search [existing reports](https://github.com/DoNoTcOdE-png/Sonora-Music-By-Uthpal/issues). Include the smallest set of steps that reproduces the problem. For playback bugs, test a second song and mention whether the issue occurs in the foreground, with the screen locked or both.

### Bug report template

```text
SONORA version and build type:
Device model and Android version:
Installation source:
Audio output (speaker, wired, Bluetooth or cast):
Network (Wi-Fi, mobile data or offline):
Signed in (yes/no only):
Steps to reproduce:
1.
2.
3.
Expected result:
Actual result and exact error:
How often it happens:
Last known working version:
```

Remove personal details, session cookies, account identifiers and tokens from screenshots and logs. Avoid posting private security reports in public issues.

### Android smoke test

- [ ] Install the APK and open it without a startup crash.
- [ ] Search for a track, start playback and confirm the progress counter advances.
- [ ] Pause, seek, skip and resume from the lock screen.
- [ ] Switch audio output and check that playback follows the selected device.
- [ ] Create a playlist, reorder the queue and relaunch with queue restoration enabled.
- [ ] Open synced lyrics and test a track without timing data.
- [ ] Apply an equalizer profile, return to flat and check the setting after relaunch.
- [ ] Complete an offline download and play it in airplane mode.
- [ ] Create a backup and test restoration on a separate test installation.
- [ ] Update a matching signed build and confirm the library remains accessible.

### Pull requests

Keep each change focused. Read the [development guide](docs/development.md) and [repository checks](docs/checks.md). Include the affected platforms, test steps and results. Add before-and-after screenshots for interface changes. Mention any migration, permission or signing implications explicitly.

## Credits and license

**SONORA maintainer:** [Uthpal Acharjee · DoNoTcOdE-png](https://github.com/DoNoTcOdE-png)

SONORA builds on the work of [Metrolist](https://github.com/MetrolistGroup/Metrolist), the earlier [InnerTune](https://github.com/z-huang/InnerTune) project and their contributors. The project also uses [MetroProto](https://github.com/MetrolistGroup/metroproto), [Opus](https://github.com/xiph/opus) and other open-source dependencies. See the [translation credits](docs/translation-attribution.md) for localization acknowledgments.

SONORA is distributed under the **GNU General Public License, version 3**. See [LICENSE](LICENSE) for the complete terms. Preserve applicable copyright and license notices when redistributing the project. Third-party components retain their respective licenses.

Music, artwork, lyrics and service trademarks belong to their respective rights holders. The software license does not grant rights to redistribute media. Use the app with content and services you are authorized to access.

