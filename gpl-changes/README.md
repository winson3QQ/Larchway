# Changes to GPL-licensed software that live outside this tree's build

This tree carries every change to GPL-licensed code that the base image is built from (`patches/`, `target/`,
`package/`). The files here are the other changes to GPL-licensed software made in the same project. They are not
applied by this tree's build; they are published here so that the source of every modification is available.

| File | Changes | Upstream and licence | Used where |
|---|---|---|---|
| `opentakserver/ots-1.7.13-pypi-removed.patch` | OpenTAKServer 1.7.13: drops two dependencies that are gone from PyPI (the same change upstream made in 1.7.14) | [OpenTAKServer](https://github.com/brian7704/OpenTAKServer) tag 1.7.13 = commit `67903c26d95552738d85be4bc3c3ff3321378dbe`, GPL-3.0-or-later | applied with `git apply` to that commit when the OpenTAKServer container image is built |
| `morse-driver/0001-spi-use-SPI_NO_CS-for-training-sequence.patch` | Morse Micro MM6108 driver (`spi.c`): SPI training sequence with `SPI_NO_CS` | Morse Micro `morse_driver`, GPL-2.0 | Raspberry Pi SPI bring-up; not part of the firmware image |
| `morse-driver/0002-spi-pi5-do-not-route-SPI_NO_CS-through-spi_setup.patch` | same driver, Raspberry Pi 5 / Pi 500 only, on top of 0001 | Morse Micro `morse_driver`, GPL-2.0 | Raspberry Pi 5 support; not part of the firmware image |
| `overlays/morse-ps-pi5-overlay.dts`, `overlays/morse-spi-pi5-overlay.dts` | Morse Micro device-tree overlays adapted to Raspberry Pi 5 (RP1 pin control) | Morse Micro overlays, GPL-2.0 | Raspberry Pi 5 support; not part of the firmware image |

Each file is the change itself: a patch against the upstream source named in its row, or the adapted file.
