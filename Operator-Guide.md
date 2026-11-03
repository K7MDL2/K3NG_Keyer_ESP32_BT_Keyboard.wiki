# Pico, ESP32 and M5Stack Core2 Operator Guide

Updated for November 3, 2026 major changes 

This page summarizes the audio, USB, MIDI, display, input and operating-control additions available in this fork of the K3NG CW Keyer.

Features depend on the firmware profile and connected hardware. A command listed for one platform is not necessarily available on another.

## Platform capabilities

| Capability | Pico 2 W with WM8960 | Other ESP32 profiles | M5Stack Core2 |
|---|---|---|---|
| Bluetooth keyboard | Supported Classic/BLE models; firmware selection applies | Supported Classic/BLE models under ESP-IDF | Existing ESP-IDF Classic/BLE keyboard support |
| Local sidetone | WM8960 codec | Existing profile-specific audio | Built-in I2S speaker |
| USB audio playback/capture | Stereo playback and mono capture | Not added | Not available |
| Two USB serial interfaces | WinKey plus terminal in composite USB build | Existing serial arrangement | Existing USB-to-UART serial port |
| USB MIDI | Composite USB build | Not added | Not available |
| TFT/touch | Selected external display | Selected display profile | Built-in LCD and capacitive touch |
| MCP23017 key/PTT outputs | Optional, up to six transmitter pairs | Optional, up to six transmitter pairs | Disabled in current profile |
| Configurable Port A role | Not applicable | Not applicable | Paddles or TX1 key/PTT |

The Core2 is the original ESP32-based M5Stack Core2, not an ESP32-S3 module. Its speaker support is not the Pico WM8960 duplex-audio implementation.

## Common operation

### Keyboard and memories

Bluetooth typing uses the existing K3NG keyboard sending and memory functions. Compact keyboards may require their Fn key to produce function keys.

- Program a memory using the existing Shift+function-key assignment.
- Play a memory using its function-key assignment.
- Core2 memory programming and playback have been tested with a Bluetooth Classic keyboard.
- Ctrl-O retains the existing sidetone mode control.
- Ctrl-Q toggles the saved beacon setting when `FEATURE_BEACON_SETTING` is enabled.

See [BT Keyboard Key Assignments](https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/BT-Keyboard-Key-Assignments) for the complete keyboard map.

### Beacon control

**Ctrl-Q** and serial **`\_`** operate the same saved beacon setting.

- Enabled: the existing beacon service repeatedly plays Memory 1.
- Disabled: subsequent beacon repeats are disabled.
- The setting is saved through the normal deferred configuration write and remains enabled after reboot.
- A temporary **Beacon On** or **Beacon Off** message confirms the selection.
- Serial help now lists `\_`.

This is a saved operating setting, not a session-only toggle. Allow the normal save interval before removing power. Disabling repeats is not a substitute for the existing abort control when an immediate stop is required.

### Display and abort improvements

Pico and ESP32 TFT builds now update CW text incrementally instead of continually repainting the whole text box. After a scroll or temporary message, the display rebuilds the text in small steps.

Keyboard, touch and terminal aborts reset the CW text insertion position. New text starts at the first column of the first row, without an old cursor position or pending leading space.

Timed messages expire reliably and normal CW text returns afterward. Legacy text-LCD support remains separate from the TFT drawing path.

### Saving settings

Most operating settings use the normal deferred EEPROM save while the keyer is idle. Do not remove power immediately after changing a setting.

On Pico WM8960 builds, changes also settle for two seconds before saving. Audio fades around the flash write; a brief silence can occur during the save.

Core2 Port A mode and polarity use separate NVS storage and are saved immediately. They do not change the existing CW-memory layout.

Older Pico/ESP32 firmware with a different EEPROM layout may reset settings and initialize memories on its first boot. Record important memories and settings before upgrading from older versions. Routine application-only Core2 flashing preserves NVS and memories.

## Pico 2 W: WM8960 and composite USB

### What the USB cable provides

The WM8960/composite firmware provides:

1. USB CDC1 for the primary interface, normally WinKey.
2. USB CDC2 for the terminal when secondary-port CLI support is enabled.
3. USB audio playback to the WM8960.
4. USB audio capture from the WM8960 microphone input.
5. USB MIDI for CW, PTT and controller integration.

USB playback is **48 kHz, 16-bit stereo**. Microphone capture is **48 kHz, 16-bit mono**. Local sidetone and feedback tones play through the codec.

Select the keyer playback/capture devices in the PC or SDR application. Select the keyer's MIDI device separately when MIDI controls are required.

Open the diagnostic terminal on CDC2 at **115200 baud with DTR enabled**. Keeping terminal traffic on CDC2 prevents it from contaminating the WinKey protocol on CDC1.

The composite firmware deliberately disables the usual 1200-baud USB-touch BOOTSEL reset. Opening or closing WinKey at 1200 baud will not put the Pico into flashing mode. Use the physical BOOTSEL procedure for UF2 updates.

### Audio commands

Extended commands start with `\:` and finish with Enter.

| Command | Operation |
|---|---|
| `\:AUDIO` | Show device audio levels and mute states |
| `\:USBPLAY 65` | Set local USB playback trim to 65% |
| `\:USBMIC 80` | Set local USB microphone trim to 80% |
| `\:SIDETONE 50` | Set local sidetone level to 50% |
| `\:SIDETONE MUTE` | Mute sidetone without losing the saved level |
| `\:SIDETONE UNMUTE` | Restore the saved sidetone level |
| `\:SIDETONE TOGGLE` | Toggle sidetone mute |
| `\:USBPLAY +` | Increase the selected level by two percentage points |
| `\:USBMIC -` | Decrease the selected level by two percentage points |

`USBPLAY`, `USBMIC` and `SIDETONE` all accept `0..100`, `+`, `-`, `MUTE`, `UNMUTE` and `TOGGLE`. With no argument, they show status.

Changing a level unmutes that path. Zero percent is silent. Device trims combine with the PC's USB audio volume/mute settings; they do not replace them.

### Bluetooth media keys

| Modifier with Mute / Volume Up / Volume Down | Controlled path |
|---|---|
| None | USB playback/master |
| Shift | Local sidetone |
| Ctrl | USB microphone |

Pico volume steps are **two percentage points**. Up/down unmutes the selected path. Mute retains its level.

Ctrl+Shift and Alt/Meta combinations are ignored. Keyboard firmware must actually send the consumer/media usage while the modifier is held; Fn behavior varies by keyboard.

In MIDI POD mode, master and USB-mic controls target the PC-side levels rather than changing local codec gain.

### Microphone gain and PTT gate

| Command | Operation |
|---|---|
| `\:MIC` | Show gain and input meter: peak, RMS and clipped-sample count |
| `\:MIC PGA 33` | Set analog PGA gain, range 0..63 |
| `\:MIC BOOST 2` | Set microphone boost, range 0..3 |
| `\:MIC ALC ON` / `\:MIC ALC OFF` | Enable/disable automatic level control |
| `\:MIC GATE 3` | Select saved microphone gate mode |
| `\:MIC TONE ON` | Substitute a clean 1 kHz test tone for the microphone |
| `\:MIC TONE OFF` | Restore microphone input |

Gain, boost, ALC and gate changes are saved. The test-tone selection is not saved.

| Gate mode | Microphone permitted when |
|---|---|
| 0 | Always; legacy tone/PTT muting still applies |
| 1 | Manual local PTT is active |
| 2 | Selected external MIDI PTT feedback is active |
| 3, default | Manual local PTT or selected external feedback is active |

Manual local PTT includes Ctrl-U and manual touch/terminal/input PTT, not automatic CW/tune PTT. Tone-monitor muting and release hold take precedence. The PC capture stream remains connected and receives silence while gated.

If audio clips at the codec input, reduce PGA or boost. Lowering digital USB-mic volume cannot remove distortion that already occurred in the ADC.

### MIDI assignments

Outgoing messages use **MIDI channel 10**.

| Function | Assignment |
|---|---|
| CW key | Note 17; velocity 127 down, zero up |
| PTT | Note 18; behavior selected below |
| Relative VFO wheel | CC20; positive 127, negative 1 |
| CW speed | CC21; Thetis-compatible 1..60 WPM mapping |
| Master volume | CC7 |
| Sidetone volume | CC22 |
| Sidetone frequency | CC3 |
| USB microphone level | CC23 |

CW events follow paddles, straight key, keyboard, memories and WinKey sending. Command-mode practice and disabled TX keying do not send CW notes. PTT reporting follows logical PTT timing and does not replace GPIO PTT.

| Command | Operation |
|---|---|
| `\:MIDI` | Show connection, modes and queue/error status |
| `\:MIDI-PTT OFF` | No outgoing MIDI PTT |
| `\:MIDI-PTT ONOFF` | Note 18 velocity 127 on, zero off |
| `\:MIDI-PTT TOGGLE` | Note 18 velocity 127 on both edges |
| `\:MIDI-MODE LOCAL` | Controls act locally; no volume/pitch CC reporting |
| `\:MIDI-MODE REPORT` | Controls act locally and report controller values |
| `\:MIDI-MODE POD` | PC master/mic controls; local speed and sidetone controls |
| `\:MIDI-VFO NORM` / `\:MIDI-VFO REV` | Set saved VFO direction |
| `\:MIDIWHEEL +` / `\:MIDIWHEEL -` | Send one wheel step for mapping/testing |

Key, PTT and VFO-wheel events operate in all three control modes. POD is the default; WM8960 sidetone always remains local.

In POD mode, incoming channel-10 controls can update PC-side master/mic mirrors and local CW speed, sidetone level and frequency. LOCAL and REPORT ignore these PC control values. PC-side master/mic mirrors are not saved.

For host setup:

- **Thetis:** use OFF when the host controls Semi Break-In, or ONOFF for explicit MIDI PTT. Do not use TOGGLE.
- **piHPSDR:** use ONOFF.
- **SDRoxide:** PTT has been tested with TOGGLE; its CW interoperability remains unresolved.
- On Linux, open the MIDI port in the receiving application; an enumerated device alone does not guarantee messages are being consumed.
- Avoid MIDI-thru loops when using host PTT feedback.

Release PTT and allow queued events to drain before changing MIDI PTT mode.

### Rotary encoder

With the encoder switch enabled, a short press advances through:

**VFO -> Master volume -> Sidetone volume -> Sidetone frequency -> CW speed -> USB microphone level -> VFO**

Hold the switch for one second to return to VFO. Releasing a long hold does not advance the menu.

The status letter identifies the selected function: **V, M, S, F, W, U** respectively. Non-VFO functions show their value temporarily.

- Volume changes by two percentage points and unmutes.
- Frequency changes by 10 Hz, limited to 300..1200 Hz.
- Speed retains existing keyer acceleration and WinKey notification.
- Encoder processing pauses during key-down/PTT and resumes when idle.
- With `rotary_switch` set to zero, the encoder is fixed to master volume.

Encoder pins depend on the build profile. Current documented assignments are GPIO2/3 with switch GPIO4 when MCP23017 is enabled, or GPIO22/14 with switch GPIO42 when disabled. GPIO42 requires a board exposing that pin; do not assume these assignments fit every Pico board.

### Audio reliability and troubleshooting

The Pico audio path includes smoothed tone edges, continuous audio servicing during feedback tones, and USB/DMA fault recovery. TFT and GPS work are reduced or deferred during audio-critical operation.

- If playback is quiet, check both device trim and host mixer controls. Linux may expose a separate ALSA PCM/master control not changed by a desktop slider.
- If microphone capture is silent, check the saved gate mode and PTT feedback before increasing gain.
- Use `\:I2CTEST` to investigate shared WM8960/MCP23017 I2C wiring. It briefly interrupts audio while comparing transfers with clocks running and stopped.
- Keep I2C/I2S wiring short, with good common grounding and appropriate pull-ups.

## ESP32: shared display, GPS and GPIO changes

Use ESP-IDF for full supported Bluetooth keyboard behavior. Arduino ESP32 builds do not support every keyboard that works under ESP-IDF.

Other ESP32 profiles retain their existing speaker/DAC and serial arrangement. This work does **not** add native USB audio or MIDI to ESP32.

Shared improvements include:

- Incremental TFT CW scrolling and reliable timed-message expiry.
- Clean text restart after keyboard/touch/terminal abort.
- Initial paddle/straight-key sampling after interrupt setup, including keys held during startup.
- A larger GPS UART receive buffer to tolerate deferred parsing.
- GPS clock redraw only when displayed time/status changes.
- Separate time and location validity; incoming serial bytes alone do not indicate a valid fix.
- Location freshness expires after five seconds; the previous grid is held for up to 60 seconds before falling back.
- Grid-change confirmation beeps are limited to once every five minutes.

GPIO34/35 are input-only and require external pull-ups if used for key inputs.

### Optional MCP23017 radio outputs

When enabled on Pico or ESP32, the expander provides six key/PTT pairs:

| Transmitter | Key | PTT |
|---|---|---|
| 1 | A3 | A4 |
| 2 | A5 | A6 |
| 3 | A7 | B0 |
| 4 | B1 | B2 |
| 5 | B3 | B4 |
| 6 | B5 | B6 |

Paddles use A0/A1, straight key A2, and B7 is spare. TX selection cycles through six transmitters.

Output latches are initialized before output directions are enabled. Writes preserve other outputs and do not clear paddle interrupts. Expander output timing and integration with the codec still require hardware validation.

## M5Stack Core2

### Display and panel buttons

Core2 uses its built-in 320x240 LCD, touch controller, power management and speaker.

CW text is **three rows of twelve large characters**. Startup prompts and timed messages use a smaller centered font. Touch-popup text wraps and centers each line.

The three printed panel buttons operate as follows:

- **A:** cycle the action page.
- **B/C:** perform the two actions shown above them.
- Touch the CW text box to abort sending.

Default pages:

| Page | B | C |
|---|---|---|
| 1 | Pause | TX enable |
| 2 | WPM up | WPM down |
| 3 | Memory 1 | Memory 2 |
| 4 | Memory 3 | Memory 4 |

The page count can be configured from one to eight, exposing up to sixteen actions. Existing short and very-long press behavior is retained.

### Speaker controls

The built-in speaker plays sidetone and feedback tones.

- `\:AUDIO` shows speaker level/mute.
- `\:SIDETONE 50` sets 50%.
- `\:SIDETONE +` and `-` use two-percentage-point steps.
- `MUTE`, `UNMUTE` and `TOGGLE` retain the stored level.
- Bluetooth Volume Up/Down use **four-percentage-point steps**.
- Bluetooth Mute toggles speaker mute.
- Media-key changes show a one-second sidetone percentage/mute message.

Volume and mute affect both sidetone and feedback tones and have been confirmed to survive a power cycle.

The configured maximum is `CORE2_SPEAKER_VOLUME`, default 96 on M5Unified's 0..255 scale. `\:SIDETONE 42` approximates the earlier reduced master level of 40/255.

Feedback tones use 1000 Hz low and 1500 Hz high. Existing sidetone frequency/mode controls still apply. Minor frequency-dependent sidetone-edge clicks may remain.

`USBPLAY` and `USBMIC` are unavailable on Core2. Its microphone, GPS, compass, expander, microSD, IMU and RTC are disabled in the current profile.

### Port A: paddles or radio outputs

| Function | PADDLES mode, default | OUTPUT mode |
|---|---|---|
| GPIO33 | Left paddle | TX key 1 |
| GPIO32 | Right paddle | PTT 1 |
| GPIO14 | Straight key | Straight key |
| GPIO25/26 | TX key 1 / PTT 1 | Left untouched |
| GPIO27/19 | TX key 2 / PTT 2 | TX key 2 / PTT 2 |

Paddle and straight-key contacts close to ground. Internal pull-ups allow Port A paddles to be unplugged for keyboard-only operation. GPIO35 is reserved and unused.

For the existing ULN2803A base, move its former GPIO33 buffer-input wire to GPIO27 to free Port A. Check the configured output polarity against the buffer wiring before connecting a radio.

| Command | Operation |
|---|---|
| `\:PORTA` | Show active/saved mode and polarity |
| `\:PORTA PADDLES` | Save paddle mode; reboot to apply |
| `\:PORTA OUTPUT` | Save TX1 key/PTT mode; reboot to apply |
| `\:PORTA REVERSE` | Toggle and save polarity immediately |

In OUTPUT mode, select **TX1** and enable TX keying to use Port A.

Default output polarity is **GND on TX, released on RX**. REVERSE changes both key and PTT to **GND on RX, released on TX**. It takes effect immediately, including on active outputs; no reboot is required for polarity changes.

Both polarities use **open-drain** GPIO. Released outputs are not driven to 3.3V; measured idle voltages depend on the connected pull-ups/load.

Build defaults:

- `CORE2_PORT_A_OUTPUT_DEFAULT 0`: paddles; use 1 for outputs.
- `CORE2_PORT_A_REVERSED_DEFAULT 0`: GND on TX; use 1 for GND on RX.

Saved choices override these defaults. The settings are stored immediately in separate NVS storage.

**Disconnect paddles before switching to OUTPUT mode.** Port A GPIO is 3.3V-rated and is not a protected radio interface. Use suitable isolation/interface circuitry; never apply radio voltages directly to the CPU pins. Live reversal changes electrical key/PTT levels, so use it deliberately with a connected transmitter.

### Beacon or keyboard-only setup

For a Core2 using a battery base without an IO stack:

1. Program Memory 1.
2. Disconnect paddles.
3. Save `\:PORTA OUTPUT` and reboot.
4. Confirm `\:PORTA` reports OUTPUT and the desired polarity.
5. Connect a suitable interface to GPIO33 key and GPIO32 PTT.
6. Select TX1 and enable TX.
7. Use Ctrl-Q or `\_` to enable/disable saved beacon repeats.

For keyboard-only local practice, leave Port A in PADDLES mode and unplug the paddles; no input rewiring is needed.

A convenient alternative to beacon mode is to simply use any memory in repeat mode (long press on touch, or Alt-Fx on BT keyboard).

## Verification and remaining checks

For Core2 Logitech K380 Bluetooth Classic and K380s BLE keyboards, memory programming/playback, display layout, speaker/volume controls, saved volume/mute, Control-Q for beacon mode toggle, Port A paddles and Port A output switching have been confirmed on hardware.

GPIO27/19 TX2 hardware testing is deferred as low priority.

On M5stack there is no external GPS pin mapping for now.  Compass over i2c not tested.  Considering BT and/or USB connection to Icom radios.

Pico/host compatibility varies by SDR application and MIDI mapping. Expander output timing, other host-radio combinations and the unresolved SDRoxide CW path should not be treated as fully validated.

External button to enter Command mode not tested, should still work.

Minimal touch testing on the Pico due to a touch panel failure, very flaky now depending on where I press the left edge.

The K380 ad K380s has not worked if ESP32 was compiled under Arduinio IDE.  It has not been tested lately.

## Related documentation

- [Project Wiki](https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki)
- [BT Keyboard Key Assignments](https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/BT-Keyboard-Key-Assignments)
- [Project README](https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/blob/main/README.md)
- [Original K3NG documentation](https://github.com/k3ng/k3ng_cw_keyer/wiki)
