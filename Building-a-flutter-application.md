**TODO/FIXME: We should simplify this a lot!**


## Get the source checkouts

### Get a flutter checkout

Please follow the instructions at [flutter/flutter/CONTRIBUTING.md](https://github.com/flutter/flutter/blob/master/CONTRIBUTING.md).

Afterwards checkout the commit 4c93831136d4a9bb25337153308f6fa2c82ee094 (to avoid any version mismatches between the repositories).

Afterwards apply [cl/474687013](https://chromereviews.googleplex.com/474687013/).

When editing the `flutter_tools` sources one needs to clear the cached snapshots:
```
rm bin/cache/flutter_tools.s*
```

### Get a flutter-engine checkout (including kernel_sdk/rasta/kernel checkouts)

Please follow the instructions at [flutter/engine/CONTRIBUTING.md](https://github.com/flutter/engine/blob/master/CONTRIBUTING.md)

Afterwards checkout the commit 2ee12a847fdebf9a65c856117061240c53f69d48 (to avoid any version mismatches between the repositories).

Afterwards add a new remote to the `dart-lang/kernel_sdk` repository:

```
flutter-engine-gclient $ cd src/dart
flutter-engine-gclient/src/dart $ git remote add github https://github.com/dart-lang/kernel_sdk.git
flutter-engine-gclient/src/dart $ git fetch github
flutter-engine-gclient/src/dart $ git checkout github/aot -b aot
```

Back in the `src` directory apply [cl/474697014](https://chromereviews.googleplex.com/474697014) and run `gclient sync`.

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

## Build the flutter app

```
flutter/examples/flutter_gallery $ ../../bin/flutter --local-engine-src-path=<path-to-flutter-engine-src> --local-engine=android_release -v build apk
```


## Use type propagation information

Patch in the version of kernel in the **flutter engine checkout**
```
# Get patch from https://chromereviews.googleplex.com/488597013/
flutter-engine-gclient/src/dart/third_party/kernel $ git cl patch 488597013
```

Patch the **flutter checkout** to use type inferencing:
```
# Get patch from https://chromereviews.googleplex.com/486047013/
flutter $ git cl patch 486047013
```

### Dump type information and view it

```
flutter/examples/flutter_gallery $ <path-to-flutter-engine-checkout>/src/dart/third_party/kernel/bin/dump.dart lib/main.transformed.inferred.dill lib/main.transformed.inferred.dill.txt
flutter/examples/flutter_gallery $ vim lib/main.transformed.inferred.dill.txt
```
