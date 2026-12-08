# scripts

Erase and flash the ring's MCU over SWD with a Raspberry Pi Debug Probe and OpenOCD.

`rpi_debug_probe.cfg` uses OpenOCD's generic `target/nrf52.cfg`, which covers the whole nRF52 family, including the nRF52833 inside the ANNA-B402.

| File | Purpose |
|------|---------|
| `rpi_debug_probe.cfg` | OpenOCD config: CMSIS-DAP adapter, SWD, nRF52 target |
| `flash.sh` | Program a `.hex`, verify, reset |
| `erase.sh` | Mass erase (also clears a locked chip) |

## Setup

Connect the probe's SWDIO, SWCLK and GND to the board's SWD pads. Power the board from its own battery or supply rather than the probe.

```bash
sudo apt install openocd
chmod +x flash.sh erase.sh
```

Check the probe can see the chip:

```bash
openocd -f rpi_debug_probe.cfg -c "init; reset halt; exit"
```

## Usage

```bash
./erase.sh                 # optional, needed if the chip is locked
./flash.sh firmware.hex
```

If the firmware uses a Nordic SoftDevice, flash the SoftDevice hex once before the application hex.
