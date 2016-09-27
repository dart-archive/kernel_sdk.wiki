**TODO/FIXME: We should simplify this a lot!**


## Get the source checkouts

### Get a flutter checkout

Please follow the instructions at [flutter/flutter/CONTRIBUTING.md](https://github.com/flutter/flutter/blob/master/CONTRIBUTING.md).


Afterwards checkout the commit `996a59aaa027fbf475fb9f73688903804683bfdd` (to avoid any version mismatches between the repositories).

Afterwards apply [cl/491677013](https://chromereviews.googleplex.com/491677013/).

When editing the `flutter_tools` sources one needs to clear the cached snapshots:
```
rm bin/cache/flutter_tools.s*
```

### Get a flutter-engine checkout (including kernel_sdk/rasta/kernel checkouts)

Please follow the instructions at [flutter/engine/CONTRIBUTING.md](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md)

Afterwards cd to the `flutter` subdirectory of your engine repository and checkout the commit `d07eb002dfa29552b3714924984e954089b4e055` (to avoid any version mismatches between the repositories).

Afterwards add a new remote to the `dart-lang/kernel_sdk` repository:

```
flutter-engine-gclient $ cd src/dart
flutter-engine-gclient/src/dart $ git remote add github https://github.com/dart-lang/kernel_sdk.git
flutter-engine-gclient/src/dart $ git fetch github
flutter-engine-gclient/src/dart $ git checkout github/aot -b aot
```

Back in the `src/flutter` directory apply [cl/487877015](https://chromereviews.googleplex.com/487877015) and run `gclient sync`.

Afterwards apply a similar patch [cl/2165543002](https://codereview.chromium.org/2165543002/) to `flutter-engine-gclient/src/dart/third_party/rasta`.

Afterwards do this:
```
flutter-engine-gclient/src/dart/third_party/rasta $ git submodule update --init
flutter-engine-gclient/src/dart/third_party/rasta $ vim flutter/flutter.platform
<edit last line to match your paths>
flutter-engine-gclient/src/dart/third_party/rasta $ cd ../kernel
flutter-engine-gclient/src/dart/third_party/kernel $ pub get
flutter-engine-gclient/src/dart/third_party/kernel $ cd ..
flutter-engine-gclient/src/dart/third_party $ ln -s <path-to-flutter-checkout> flutter
```

## Build the local flutter engine

Please follow the instructions at [flutter/engine/CONTRIBUTING.md](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md) to build `android_release` configuration.

It might be necessary to also build the `generate_patched_sdk` target with ninja.

## Build the flutter app

```
flutter/examples/flutter_gallery $ ../../bin/flutter --local-engine-src-path=<path-to-flutter-engine-src> --local-engine=android_release -v build apk
```


## Dump type inferred type information

```
flutter/examples/flutter_gallery $ <path-to-flutter-engine-checkout>/src/dart/third_party/kernel/bin/dump.dart lib/main.transformed.inferred.dill lib/main.transformed.inferred.dill.txt
flutter/examples/flutter_gallery $ vim lib/main.transformed.inferred.dill.txt
```
