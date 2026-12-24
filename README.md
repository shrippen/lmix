# lmix

Live production for Linux in one native window: a software vision mixer and a show runner that
plays cue lists with GO. For theatre, exhibitions and live streams.

## Features

- Pages Mix, Show, Audio, Outputs and Setup over the same inputs, outputs and show file.
- Three processes: the Qt window, the control process `lmix-core` and the media engine
  [strom](https://github.com/shrippen/strom) (GStreamer). A crash of the window stops no picture
  and no cue.
- Remote control over HTTP and WebSocket, OSC, TCP, MIDI and browser pages
  ([`examples/`](examples/README.md)).
- Cue lists from Markdown scripts with `lmix-script` ([`docs/DREHBUCH.md`](docs/DREHBUCH.md)).
- English and German.

## Requirements

Linux, Rust, GStreamer 1.24 or later with the `qml6` plugin, Qt 6 and Kirigami (KF6). Packages
per distribution: [`docs/BUILD.md`](docs/BUILD.md).

## Run

```bash
git submodule update --init
./start.sh            # engine, lmix-core and window with test inputs; CUDA mixer (NVIDIA)
MIXER=gl ./start.sh   # AMD/Intel
```

`./start.sh [mix|show|audio|outputs|setup|both]` picks the page; `scripts/run-local.sh` lists the
settings.

## Development

Build and test commands: [`docs/BUILD.md`](docs/BUILD.md).

- [`ARCHITECTURE.md`](ARCHITECTURE.md): parts and layers.
- [`PROJEKT.md`](PROJEKT.md): fixed decisions.
- [`docs/LASTENHEFT.md`](docs/LASTENHEFT.md) (mixer),
  [`docs/LASTENHEFT-SHOW.md`](docs/LASTENHEFT-SHOW.md) (show).
- Related: [lmix-tools](https://github.com/shrippen/lmix-tools), tools for NDI and OMT.

## License

[MIT](LICENSE). strom is MIT or Apache-2.0.
