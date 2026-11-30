# Practices app

The Practices bundle, authored TSX pages, timing engines, movement geometry
and embedding contracts live here alongside this repository’s media.
The app has no source imports from Breeze.

Build the hosted bundle from this repository:

```sh
ziran bundle --project --offline --define KRYON_HOSTED_UI \
    --entry practice:Main -o build/practices.zx app/src/native/practice.zi
```

Breeze consumes the pinned `practices` dependency and supplies the audio,
notification, persistence, locale and drawing host functions declared by the
app. The records in `src/host` define that boundary. Breeze still owns the
session orchestration adapters while they are separated from its application
state; those adapters are not part of this package.
