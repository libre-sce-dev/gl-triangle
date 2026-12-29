# OpenGL Triangle

A small PS4 and PS5 homebrew sample: a triangle drawn with OpenGL ES 2 through EGL
(Mesa), over a pulsing background, for 30 seconds. It shows the least a
program needs to put OpenGL on the screen with the
[LibreSCE SDK](https://github.com/libre-sce-dev/sdk), and how
to package it with Mesa's libraries.

## Building
With the SDK and its libraries from
[pacbrew](https://github.com/libre-sce-dev/pacbrew/releases):

```sh
/opt/libre-sce-sdk/bin/orbis-cmake -S . -B build-ps4
make -C build-ps4
```

That gives `build-ps4/IV0000-BREW95439_00-GLTRIANGLE000000.pkg` to install.
For the PS5, use `prospero-cmake`, and another folder, e.g. `build-ps5`.
Prebuilt pkgs are on the [releases](../../releases) page.
