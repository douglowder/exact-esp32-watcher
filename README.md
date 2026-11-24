# exact-esp32-watcher

[Exact](https://github.com/expo/exact) apps on a [SenseCAP Watcher](https://www.seeedstudio.com/watcher) (ESP32-S3, 412 × 412 round SPD2010 QSPI panel, SPD2010 touch, a knob, 8 MB PSRAM), with no app compiled into the firmware. The app runs on a Mac and reaches the board over its USB serial line.

One firmware does two things:

1. **Thin client (stream the pixels).** The Mac runs the app on a software RGB565 surface, resamples each frame's damage to 412 × 412, diffs it against what the board already shows, and sends an AREA packet. Touch and the knob come back as inputs. No runtime and no app on the board.
2. **Plan mode (stream the plan).** The Mac sends the app itself as a plan blob. The board reads it into PSRAM, points each `CodeFn` at a trampoline into the `rt_vm` interpreter, and runs it on `exact_rt` with its own touch and knob. A new app needs no flash.

The Mac host, the interpreter, the plan blob and the protocol are all in [exact-cpp](https://github.com/douglowder/exact-cpp), the `exact-cpp/` submodule. This repo holds only what knows the Watcher: the firmware, its panel driver, and the flashing tool.

## Layout

| Path | What it is |
| --- | --- |
| `exact-cpp/` | exact-cpp, as a submodule: `rt/` (the core), `rt-vm/` (the interpreter and plan blob), `stream-proto/` (the protocol), `stream/` (the Mac host) |
| `firmware/watcher_stream/watcher_stream.ino` | The firmware: the packet reader, the AREA decoder, the SPD2010 panel over QSPI, SPD2010 touch over I²C, the knob (GPIO 41/42, button on PCA9535 P0.3), and plan mode |
| `firmware/watcher_stream/esp_lcd_spd2010.{c,h}` | The panel driver, vendored from Espressif (Apache-2.0; see `NOTICE`) |
| `tools/build_firmware.sh` | Builds the firmware |
| `tools/flash.py` | Writes it to the spare OTA slot, keeping the installed firmware |

## Requirements

| Item | Version | Install |
| --- | --- | --- |
| [arduino-cli](https://arduino.github.io/arduino-cli/) | 1.5.1 or later | `brew install arduino-cli` |
| Arduino core `esp32:esp32` | 3.3.10 | see exact-cpp's README |
| M5GFX | 0.2.26 | `arduino-cli lib install M5GFX@0.2.26` (the firmware uses its FreeSans font data, not the library) |
| Python 3 | standard library only | for `flash.py` and the agent tools |
| A SenseCAP Watcher and a USB-C data cable | | |

## Get the code

```sh
git clone --recursive https://github.com/douglowder/exact-esp32-watcher.git
```

In a clone made without `--recursive`, run `git submodule update --init`.

## Build and flash

```sh
tools/build_firmware.sh
arduino-cli board list      # a /dev/cu.usbmodemNNNN port
python3 tools/flash.py /dev/cu.usbmodemNNNN build/firmware/out/watcher_stream.ino.bin
```

`flash.py` writes only the spare OTA slot and one otadata sector, so the firmware already installed stays put; `flash.py PORT --back` boots it again. The Watcher it was built for keeps its bootloader's partition table at `0x10000` while the Arduino libraries read `0x8000`, so `flash.py` gives the app its own table there, with its `nvs` in the unused tail of its slot. It refuses a board with no OTA table at `0x10000`.

If a connected board shows no serial port at all, check whether macOS is waiting for you to allow the accessory: the device enumerates but publishes no interfaces until then, which looks exactly like a dead cable.

## Run

Build the Mac host once, from the submodule:

```sh
exact-cpp/stream/tools/gen_vm.sh
make -C exact-cpp/stream
```

Then:

```sh
exact-cpp/stream/build/host/exact-stream --port /dev/cu.usbmodemNNNN knob          # pixels
exact-cpp/stream/build/host/exact-stream --plan --port /dev/cu.usbmodemNNNN knob   # the plan
```

The knob turns `ArrowLeft` and `ArrowRight`, a click is `Enter`, a hold of 0.6 s is `Escape`, and a hold of 2 s moves to the next app. In plan mode the host's agent pseudo-terminal reaches the runtime on the board, so `exact-cpp/tools/agent.py PTY state | key | screenshot` drives it.

With no hardware, `exact-cpp/stream/tools/stream_test.py` runs the host against a fake board.

## State of this repo

The firmware here is [Ray He's proof of concept](https://github.com/rayhe/exact-cpp-watcher-poc/commit/46b5600a5200b9414e82a88f840c6a0507fb43fc), moved out of that tree unchanged except for taking `rt_vm` and the protocol as Arduino libraries rather than as copies under the sketch. His measurements on the hardware:

| Thin client | |
| --- | --- |
| Firmware | 393 KB (thin client only) |
| Full-screen keyframe | 5–25 KB encoded; 44–120 ms including a 21 ms panel push |
| Key to panel, knob app | median 14.0 ms |

| Plan mode | |
| --- | --- |
| Firmware | 845 KB, any app |
| Blob | knob 8.5 KB, metronome 13.6 KB, level 21 KB, motion 22 KB, badge 710 KB |
| Sent to running | knob 94 ms, motion 154 ms, badge 2.85 s |
| Agent key to frame pushed | 17.8 ms |

**Not verified here.** Nobody has run this build on a Watcher. It compiles, and `vm_check` in exact-cpp holds the interpreter to the compiled C++ frame for frame, but no claim above has been reproduced on hardware by this repo's authors.

**Known gaps**, from the proof of concept:

- Plan mode lays out at the board's size, so an app written for 468 × 466 is cropped rather than scaled.
- Host extensions (`attitude`, `init-badge`) do not run on the Watcher, so the level app has no tilt and the badge no profile. The protocol's `INPUT` packet carries only keys and touch.
- The Mac plays an app's sounds in thin-client mode; the Watcher's speaker is unused.
- The serial line bounds a big plan: the badge blob is 710 KB, mostly fonts and images. Wi-Fi would be a transport change behind the same packets.

## License

MIT, the same as [Exact](https://github.com/expo/exact), except the vendored panel driver, which is Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
