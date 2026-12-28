# synapse-engine

Builds the [Chromium Embedded Framework](https://github.com/chromiumembedded/cef) (CEF) for Windows x64 from source, on GitHub's free standard runners.

It differs from the [official builds](https://cef-builds.spotifycdn.com/index.html) in one way: H.264 video and AAC sound play, through the decoders that come with Windows. FFmpeg's own decoders for these formats are not in the build. H.264 needs graphics hardware that decodes it.

- `CEF_VERSION`: the version built, as in the official archive names.
- `patches/`: changes added to those that CEF makes to Chromium.
- `build-request`: change the number in it to start a build of the same version.

## Running a build

A push to a `claude/` branch that changes one of the three starts **Build CEF**; merging into `main` does not. It can also be started by hand in the Actions tab. A build from nothing takes about a day: each job builds for five hours, then hands its tree to the next one. A failed run keeps its tree for seven days, and `resume_run` with `resume_part` carries on from it. The next build of the same branch starts from the objects of the last one.

The result goes in a draft release, with its SHA-256 and `args.gn`.

## Origins and licences

- The scripts and workflows come from [BoCEFwPC](https://github.com/KodeinKoders/BoCEFwPC) by Kodein Koders, cut down to Windows x64 and changed to use Windows' decoders. MIT, see `LICENSE`.
- `patches/platform_codecs.patch` comes from the sol-browser project's fork of CEF, unchanged.
- CEF and Chromium are under BSD licences, and Chromium's FFmpeg under the LGPL. Each build has their notices.

H.264 and AAC are covered by patents in many countries. Whoever distributes a build is responsible for the licences that apply.
