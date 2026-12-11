# Hapticlabs

Design haptics in [Hapticlabs Studio](https://www.hapticlabs.io), feel them on your phone while you design, and play them in your app with the packages below.

## Which package do I need?

All of them play `.ahap` files, Apple's format for Core Haptics patterns, with the audio the files link. The React Native, Flutter and Unity packages play the same `.ahap` file on iOS and Android, also in sync with a video.

| You build with | Package | Get it from |
|---|---|---|
| React Native | [react-native-hapticlabs](https://github.com/HapticlabsIO/react-native-hapticlabs) | [npm](https://www.npmjs.com/package/react-native-hapticlabs) |
| Flutter | [hapticlabs_player](https://github.com/HapticlabsIO/flutter_haptics_player) | [pub.dev](https://pub.dev/packages/hapticlabs_player) |
| Unity | [Hapticlabs Player for Unity](https://github.com/HapticlabsIO/unity-mobile-player) | [OpenUPM](https://openupm.com/packages/io.hapticlabs.unityplayer/) |
| Swift, on iOS | [HapticlabsPlayer](https://github.com/HapticlabsIO/swift-hapticlabs-player) | Swift Package Manager, by the repository's URL |
| Kotlin, on Android | [ahapplayer](https://github.com/HapticlabsIO/android-ahapplayer) | [Maven Central](https://central.sonatype.com/artifact/io.hapticlabs/ahapplayer) |

Also for Android:

- [xmlplayer](https://github.com/HapticlabsIO/android-xmlplayer) plays Android's vibration XML files. The React Native, Flutter and Unity packages play them too.
- [androidplayer](https://github.com/HapticlabsIO/androidplayer) plays Hapticlabs' older HAC, HLA and OGG files. For new projects, use ahapplayer.

The players build on two engines, which play haptics of any format with linked media: [swift-haptics-engine](https://github.com/HapticlabsIO/swift-haptics-engine) and [android-haptics-engine](https://github.com/HapticlabsIO/android-haptics-engine).

## Learn more

- [Documentation](https://docs.hapticlabs.io/mobile/): how to export haptics from Studio and play them on mobile devices
- [hapticlabs.io](https://www.hapticlabs.io)
