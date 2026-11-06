# November 6, 2026 Change Notes - Platform Cleanup, Module Extraction, and Keyboard Consolidation

These notes cover commit `600b2b6` (November 5, 2026), following the previously published audio/decoder work. Prepared November 6, 2026 for copying to the GitHub change-note wiki.

## User-visible fixes

- Fixed the Pico WM8960 TFT status row not showing **T** during Ctrl-T tune or keyboard-sent CW. The cached T/R icon now updates before the key-down/audio display guard, while other display work remains deferred.
- Typed Bluetooth keyboard CW now uses the same PTT hang/tail policy as paddle sending. The icon follows actual PTT state, including the hang period.
- Serial/WinKey text and memory playback retain their automatic-send PTT timing. Mixed keyboard/serial buffer entries retain their own source information.

## Supported platforms

- Retained ESP32 and Pico RP2040/RP2350 architecture selection.
- Retained Teensy 4.0/4.1 architecture scope, but firmware bring-up is still pending. Missing Teensy feature/pin/settings profiles now produce an explicit diagnostic.
- Removed obsolete board-selection/include branches for AVR, Due/SAM, SAMD, STM32, PIC32, and older Teensy targets.
- Preserved existing ESP32/Pico pin assignments, feature defaults, serial selection, and Pico Bluetooth flash-bank layout.
- Documented the platform matrix and isolated build commands. ESP32 uses ESP-IDF for full supported Bluetooth keyboard operation; Pico uses Arduino-Pico.

## Functional module extraction

Moved low-risk, pure helpers out of the main implementation into separately compiled modules:

- `keyer_diagnostics.cpp/.h`: foreground diagnostic-stage names.
- `keyer_gps.cpp/.h`: eight-character Maidenhead conversion and GPS freshness/location-holdover checks.
- `keyer_morse.cpp/.h`: Morse-number character lookup. The existing wrapper still handles configured options, unknown-character fallback, and optional error tones.

Removed unused GPS formatting helpers (`ftoa`, `intToStr`, and `reverse`), the unused `NMEA_MAX_LENGTH` macro, and the declaration-only `ConvertToMinutes`.

The Arduino sketch was already a shim; the implementation being gradually split is `main.cpp`. GPS polling, grid persistence, clock updates, decoder algorithms, and CW element timing were not redesigned. Web-server extraction remains deferred.

## Bluetooth keyboard consolidation

- Removed physical PS/2 and USB-host keyboard implementations, initialization/reset paths, pin settings, and obsolete configuration suggestions.
- Preserved Bluetooth and touch-button command handling, including memory commands and numeric entry.
- Renamed the shared dispatcher to `service_keyboard_commands` and its helpers to transport-neutral `keyboard_*` names.
- Centralized the unchanged US, German, and French command codes in `keyer_keyboard_codes.h`, using `BT_KEY_*` names.
- Preserved Bluetooth pairing/reconnect, queues, task/core handling, and media-key behavior.
- Defining the removed `FEATURE_PS2_KEYBOARD` or `FEATURE_USB_KEYBOARD` options now produces an explicit build error directing users to `FEATURE_BT_KEYBOARD`.

USB device CDC serial, audio input/output, MIDI, and CW-to-computer keyboard output are unaffected. USB mouse code and its library remain in place; dormant external keyboard libraries were not deleted.

### Configuration compatibility

- Renamed `configuration.wpm_ps2_usb_keyboard` to `configuration.wpm_keyboard` without changing field type, order, EEPROM layout, or saved values.
- Renamed the LCD character option to `OPTION_KEYBOARD_NON_ENGLISH_CHAR_LCD_DISPLAY_SUPPORT`. The old `OPTION_PS2_NON_ENGLISH_CHAR_LCD_DISPLAY_SUPPORT` spelling remains a compatibility alias.
- No settings reset is required.

## Validation

- Waveshare RP2350B Plus W firmware build passed.
- ESP-IDF 6.1 M5Stack Core2 application build passed.
- Platform/layout tests cover supported selectors, unsupported-target rejection, removed keyboard feature rejection, EEPROM layout checks, and all 256 diagnostic-stage values.
- GPS tests cover 129,625 coordinates, known grid vectors, output bounds, and freshness/holdover boundaries.
- Morse tests cover all 510 dit/dah patterns through eight elements across 16 option combinations.
- Shared ESP32 host tests cover TFT rendering, color retention, GPIO inputs, and legacy text-LCD behavior.
- Core2 GPIO/touch and expander host tests passed during cleanup.
- All six targeted WM8960 audio/encoder integration variants passed after the PTT changes. New tests verify exact paddle-equivalent keyboard release thresholds across the three manual hang/tail policies, with and without WinKey support, plus mixed-source buffers and held-tune icon behavior.

These are targeted regression results, not a claim that every optional feature or the full inherited test suite passed.

## Hardware status and remaining checks

- USB audio operation was confirmed after flashing the cleanup UF2; no audio implementation change was needed for the reported silence.
- The tune/keyboard T/R icon fix was confirmed on hardware.
- The subsequent paddle-style keyboard PTT hang change passed builds and host tests; hardware confirmation is still pending.
- Teensy firmware bring-up and broader board/peripheral validation remain future work.

Commit `600b2b6` is local only at the time these notes were prepared. These notes do not publish firmware, push commits, or update the wiki.


# November 5, 2026 - Pico WM8960 receive decoder and encoder controls

## Highlights

- Added CW receive decoding entirely on the keyer for Pico builds with WM8960 USB audio. No PC decoding service is required.
- Added a four-encoder assignment framework, a touch-enabled encoder menu, and persistent receive/menu settings.
- Added independent Local Volume control for listening without reducing the audio supplied to the decoder.
- Reduced foreground stalls during display updates, encoder adjustments, and terminal backpressure.

## CW receive decoding

- Decode the selected left or right USB speaker PCM channel before local playback gain/mute. Stereo channels are not summed.
- Display received text in cyan by default, alongside locally sent text, and send receive text to CDC2 only. The primary WinKey CDC channel is not used for received text.
- Provide threshold, receive center frequency, fixed/automatic WPM, and channel controls:

  ```text
  \:RXTHRESHOLD 76
  \:RXFREQ 700
  \:RXWPM 27
  \:RXCHANNEL 0
  \:RX
  ```

- Threshold 0 disables receive DSP. Values 1..100 select an amplitude floor and adaptive detection sensitivity; higher values are stricter.
- Support receive centers from 300 through 1200 Hz and fixed speeds from 5 through 60 WPM. RXWPM 0 enables automatic learning.
- Automatically track tones within +/-40 Hz of the selected center, bounded to 300..1200 Hz. The selected center remains the saved/menu value.
- Require supported tone evidence before changing frequency, use a 20 Hz switching deadband, and retain a lock until 150 ms without credible matching tone.
- Report tracked frequency and switch count separately in RX status.
- Improve fading response, coherent-tone discrimination, short-dropout bridging, and short-noise-mark rejection.
- Rescue short, credible dits after a dah without feeding clipped durations into automatic speed learning.
- Treat low-quality isolated marks provisionally: retain a weak onset if another element follows within the character, but reject an unsupported lone mark.
- Reset partial decoding on stream discontinuities, overflow, USB lifecycle changes, or receive reconfiguration.

## Encoder menu and audio controls

- Support up to four configured encoders with independently assigned controls. Additional encoders require valid, nonconflicting GPIO assignments.
- Available controls: VFO, Master Volume, Local Volume, Sidetone Volume, Sidetone Frequency, CW Speed, Microphone Level, Output Route, RX Threshold, RX Frequency, and RX WPM.
- Use a wrapping Select/Adjust menu with current values, enlarged selected control, adjacent controls, and range indicators where applicable.
- Support touch selection and dragging, long-press closure, idle timeout, and centered adjustment popups.
- Default menu selection sensitivity is two decoded encoder pulses; adjustment sensitivity is unchanged.
- Local Volume affects only WM8960 USB playback listening level/mute. In POD mode, Master Volume continues controlling the PC.
- Local playback mute does not stop receive decoding.
- Select speaker, headphone, both, or neither codec output without disabling USB audio capture or receive decoding.

## Settings persistence

- Save encoder assignments/selections, selection sensitivity, popup preferences, output route, and RX settings in a versioned, checksummed LittleFS record.
- Preserve existing EEPROM volume, speed, sidetone, and CW memory layouts.
- Migrate earlier menu records while preserving assignments and receive settings.
- Coalesce saves while idle, pause audio around flash operations, verify temporary writes, and replace the settings file atomically.
- Initialize only a completely erased filesystem partition. Nonblank partitions that fail to mount are not automatically formatted.
- Report storage failures on CDC2 rather than silently overwriting settings.

**Pico build requirement:** retain the 4 MB flash / 64 KB filesystem selection
(`flash=4194304_65536`). Changing partition layout can invalidate stored settings.
Allow at least five seconds idle after changing settings before powering off.

## Servicing and diagnostics

- Bound Pico WM8960 TFT append and repaint work to two characters per pass; preserve legacy text-LCD behavior.
- Split large scroll/menu/popup clears into smaller fills with receive servicing between operations.
- Service receive decoding between foreground stages, encoder actions, and labels.
- Service receive decoding during CDC2 write backpressure outside the USB mutex, retaining existing timeout/error behavior.
- Report PCM/text drops, pending queue samples, maximum receive service gap, maximum processing time, and longest foreground stage.
- A foreground stage's total duration can include cooperative receive servicing; it is not necessarily an uninterrupted decoder stall.

## Other included changes

- Name the TFT_eSPI `setup_t` structure for compatibility.
- Select the M5Stack Core2 ESP32 development display profile and enable BLE in that profile.
- Disable ESP32 bootloader logging in the checked-in configuration.
- Include the pending updates to the tracked Hosyond precompiled application and bootloader images.

## Validation and limitations

- RP2350B/Waveshare RP2350B Plus W build succeeds using repository component libraries, Bluetooth enabled, and the 64 KB filesystem layout.
- Host tests cover fixed/learned speed, stereo selection, detection thresholds, fading/noise, short marks, stream recovery, frequency handovers, and search-boundary frequencies.
- Fixed-speed tests include every integer speed from 5 through 60 WPM. Isolated E/T tests cover that range at multiple frequencies.
- Six focused encoder/audio/display integration configurations pass.
- Production frequency tracking matches offline recording experiments; the mixed-caller reference recording makes 14 switches and recovers repeated AB4PP exchanges with zero replay PCM drops.
- Hardware observations before the final publication showed zero PCM/text drops and maximum receive service gaps around 180 ms. These are observations, not universal timing guarantees.
- Noisy, overlapping, fading, or irregular hand-sent CW still produces errors. Weak isolated E/T characters may be suppressed, and first-element acquisition may miss part of a caller.
- Fixed WPM matching the sender remains recommended when Auto learning becomes unstable.
- Tracking adds foreground DSP work. Monitor processing-time and queue/drop diagnostics on hardware.
- Automatic letter/word-gap experiments and DeepFist neural decoding research were **not applied**. Decoding remains entirely on the keyer.

This release does not change the existing USB audio, MIDI, or dual-CDC endpoint layout.


### Pico, ESP32 and M5Stack Core2 - Updated for November 3, 2026 major changes 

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

______________# Pico, ESP32 and M5Stack Core2 Operator Guide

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

______________________________
### Main Branch

Sept 16, 2026
 * Optimized several areas for performance

August 4, 2026
* Fixed mDelay(0) issue for ESP32 when connecting to BT.
* Pico: removed a long delay in ConnectorPair.
* Pico: Update the blue 'B' icon in status line to black and post up 'Lost Connection' message when keyboard is lost.

August 3, 2026
* PICO: BT Classic (K380) keyboard will not pair after arduino-pico board package update 5.7 or higher.  Related to BTStack external library issue.
* Fixed a small delay present after every pair of dit/dahs caused by getTouch().  Skip out of checkTouch() while paddles are operating, no need for touch then.  This affected resistive touch displays.
* Add EMA smoothing for touch reads.
* Changed all myDelay(1) to myDelay(0). 0 results in a yield(), no delay.
* Some minor updates related to some Feature on/off interdependencies
* Tested against arduino-pico v6.0.0 and pico-sdk 2.3.0.
* PICO: enabled code training for Pico image as default.
* Fixed a string build error in the code training.

July 27, 2026
* Optimized some wait loop delays and touch response areas.

June 27, 2026
* Hand merged SP5DNA Ultimatic Keyer bug fixes from main K3NG repo.   
* PICO: GPS_TX_PIN setting in keyer_pin_setting.h can now to set to '-1' to free up that GPIO pin for other purposes.  This requites arduino-pico library v5.6.1 or newer.  Pico precompiled image file updated to include this and the Ultimatic bug fixes above.

June 19, 2026
* FEATURE_BUTTONS and FEATURE_COMMAND_MODE now work.  Be sure to assign a valid ADC pin and pull it to 3.3VDC to prevent false command mode switching.  Default is set to 1 button but can be many more.   These are off by default.  Intent is to add a long press to an existing button to enter/leave command mode and not require any hardware buttons.  The TFT status row already has an icon for command/normal mode. There is also a unique beep sequence when changing modes.
* Several changes to compile under esp-idf v6.0.1.  New toolchain enforces several new rules, some deprecated items have been fixed.  One is on the Timelib, another in TinyGPS (all in components folder).  When updating and you are using Arduino with esp-idf, be sure to update your arduino/libraries libs to match the version in the components folder which have the few updates.  TFT_eSPI had a few small changes as well.  See the Building with Arduino Wiki if you have forgot about these.
* Using adrduino-eps32 v3.3.10.  There is a new struct member blockdev in the arduino-esp32 lib LittleFS.h that may need to be added or removed if the compiler complains, which it might when switching between esp-idf versions.  Look at the code change history for a longer description with the actual struct included if it is not obvious.  Eventually the lib will catch up with the toolchain.

Here is where blockdev is added.  Comment it in or out as needed.  The compiler will complain that it is either missing or it does not know what it is depending on the version of esp-idf.  Here I have it commented out.

    K3NG_Keyer_ESP32_BT_Keyboard\managed_components\espressif__arduino-esp32\libraries\LittleFS\src\LittleFS.cpp

    esp_vfs_littlefs_conf_t conf = {
     .base_path = basePath,
     .partition_label = partitionLabel_,
     .partition = NULL,
     //.blockdev = NULL,
     .format_if_mount_failed = false,
     .read_only = false,
     .dont_mount = false,
     .grow_on_mount = true
    };

For esp-idf V6 you need to change some CmakeLists.txt files in some of the Espressif provided managed components. 

In the file K3NG_Keyer_ESP32_BT_Keyboard\managed_components\panigrah__esp32-idf-hd44780\CmakeLists.txt update the REQUIRES line with this.

    REQUIRES driver  esp_driver_i2c esp_driver_gpio esp_driver_spi  

For K3NG_Keyer_ESP32_BT_Keyboard-main/managed_components/espressif__spi_bus/spi_bus.c, make a similar update.

    REQUIRES driver esp_driver_gpio esp_driver_spi

* Pico2W (Arduino IDE v2.3.10) and esp32 (esp-idf v5.5.4 or v6.0.) both still work the same as before, including the BLE an BT classic quirks between them.
* The branch TEESNY_MIDI_Dev is work in progress to enable MIDI keyer message primarily for use with SDR apps.  It works for CW paddles and can be easily expanded to handle encoders and switches to act as a control pod.  The TFT display used for now is RA8875 (4.3") or RA8876 (7") - I am using my Teensy SDR chassis to test/dev with.  The TFT library is made to use as many of the existing TFT_eSPI functions as possible through macros or wrapper functions. There is a lot of work to do to make this usable.  I did have MIDI working on the ESP32 and Pico but you lose the serial port due to USB hardware limitation, only 1 can exist.  For ESP32, need to move to a CPU with native USB like the ESP32-S3. That has its own problems like no BT classic support and whole different BT library.  If no BT keyboard is desired, then can use existing CPUs.  One thought is to use a Teensy4 as just the MIDI engine and USB bridge, connected to ESP32 tx_key_lines and PTT_lines, primary serial (USB data from IO pins), and secondary hardware serial ports where the Teensy will just bridge the 2 serials through to the USB.  The other IO line are translated to MIDI and out the USB for SDR apps.  The original IO lines can still be brought out via a buffer. This is a very low dev effort at the cost of adding a 2nd CPU.  The Teensy4 was chosen because it supports multiple serial, audio, MIDI channels over the USB and I know how to customize those channels from my Teensy4 SDR project, which uses the same RA887x displays (I borrowed my SDR code).

April 20, 2026
* Removed several compiler warnings for required but unused variables.
* Added the font (fixed or GFXFF type) to all drawstring() and button inits to help address a font size corruption issue found when compiling in Arduino IDE in LINUX.
* Added #define LCD_ROTATION x to keyer features and options file for each TFT type display.  x is 0-3, 3 is typical.  If you have touch and you choose to rotate the display then you must also update TOUCH_BITS vale in keyer pin settings.h file to match.
* Improve TFT_eSPI display config selection to work under Arduino IDE for ESP32 and Pico.
* A newer version of the Hoysond 3.5in display has the touch flipped vertically.  Can change set bit 2 in the value of TOUCHBITS to invert the Y axis to correct it and have it match the drawn screen layout.

Mar 19, 2026
* Pico: Better BT keyboard connect/lost status on screen.
* Pico: Added SCAN_ONCE for Pico.  ESP32 already has it.
* Pico: Added USE_CONNECT_ON_CORE1 so BT can connect in the background without FreeRTOS.  Teh only other workload on Core1 is GPS when USE_CORE1 is set.  GPS time updates are blocked if there is a keyboard scan.  When USE_CORE1 is off, GPS is only blocked while PTT is active to preserve best possible CW dit-dah timing.
* Pico: If USE_CORE1 & &USE_CONNECT_ON_CORE1 then GPS is run on Core 1.  If BT is scanning (blocking for 5 sec each scan) GPS is also called for an update between scans.
* Pico: added free memory print every 5 minutes to check for issues on long term runs.
* The BLE keyboard is working really good now and now pairs, connects and reconnects quickly in the background. All normal functions work right from bootup.  BT Classic is also good except for the need to pair after any disconnect.

Mar 18, 2026
* ESP32/Pico: No feature changes, removed event queue and replaced simple variable due to Pico required changes.
* Pico: Removed all tasks as FreeRTOS is not compatible with the BT stack.  Still can use setup1/Loop1 though.  Only GPS is setup to run on Core1 when USE_CORE1 is set for now.  Removed delays that impacted keyer dot-dash timing.  
* Pico: Arduino-pico update contains many improvements for BT.  No discnnects, no overlapping scans, paring seems to work proper on 1st try now.  Early tests show BLE works good now with quick reconnects.  BT Classic still needs pairing after disconnects but requires no PIN and stays connected now.  Longer term testing required to verify.
* Pico Display Cal: For unknown reason, the 3.5" XPT-2046 based touch screen cal data changed.  It now matches the same values used on the ESP32 Hoysond resistive screen, same touch controller.  New UF2 image file posted, dated 3/18/2026.

Feb 27, 2026
* ESP32: Removed need for PIN code for BLE keyboards. Still have to push the K380s BLE keyboard Pair button to reconnect, but it is faster and easier now.  The K380 still needs a PIN code (for now), and once paired it will reconnect after any disconnect, in session or reboot.
* ESP32: Re-enabled Scanning in the background (SCAN_ONCE is OFF).  Same as the Pico now.  It is scanning nearly continuously until connected.
* ESP32: Turned Main Loop Task back on by default.  Turned i2c Compass off by default. Touch, BT, Main and GS are running in tasks now by default.  Main on Core 0, the rest on Core 1.  Nearly the same on the Pico.
* Did you know?  On the ESP32 (Pico not tested) you can have 2 BT keyboards connected at the same time.  I have the K380 and K380s connected.
* Can unpair pressing the BOOT button on the Pico.  Need a way to do that on the ESP32.  Might make PIN code a compile-time option.

Feb 26, 2026
* Pico: Fixed missing Lost Connection message.  
* ESP32: Fixed crash in check_BT_keyboard() when a modifier key was pressed before any other key while running in a task.

Feb 24, 2026
* Field Test required!  See below changes to discover why.  This build is quite different than before.  If you have crashes, please open a bug with your serial terminal content observations.
* Changed button touch timing to allow longer times for short press, and wider dead band between the short and long press to help avoid unintended long press events.
* Continued rework to get each task type to run cleanly, on either Core 0 or Core 1.  Main loop is set for Core 0.  All can run in the main loop if you turn off the tasks.  Finally got the Pico BLE to run well in or out of a task, on either core.  There is a priority counter at startup to sequence the task startups to deal with some inter-process dependencies.
* The feature config and the precompiled images are all running most features in a task.  GPS, BT, and GT911 i2c touch controller are configured to run on Core1.  This will need some field testing to see how reliable it is.  Perf is good here.  Some advantages of running BT and GPS are they can run independently so BT connect events no longer hold up other processes.  GPS time runs uninterrupted during BT scan and connect and during TX.  I have task priorities also set to my best guess.  All this runs while doing 50WPM setting with no interruptions.
* With tasks enabled for BT, it can now scan and connect in the background.  Before it was only 1 cycle at bootup for keyboards requiring pairing.  
* ESP32: There is a new #define SCAN_ONCE that forces a single bootup BT scan like it was before now running in tasks.
* ESP32: The K380, once paired, reconnects fast in session, and after reboots when you touch a key.  The K380s requires a PIN code at each connection.
* Pico: The K380 requires pairing each boot but no PIN required so it is decently fast.  The K380s BLE once paired, reconnects automatically in session at bootup once you touch a key.
* Pico: There is a quirk for the K380s initial pairing.  The pairing info is stored in the app image so each time a new image is uploaded, it may affect the content.  This usually means you have to pair and reboots up to 3 or 4 times as each stage or 2 per boot sorts out the storage (my working theory).  Once initially paired it seems stable and clean.
* Pico: To pair a new keyboard, while the keyer is running, hold the BOOT button down for a long time.  On the terminal only today, you will see the pairing code.  The pairing message is not displaying on screen right now when running in tasks.  The connect message always works for some reason.  A serial terminal is recommended for these actions until this is sorted out.
* Pico: Fixed missing modifier keys.  Now CTRL, ALT, SHIFT, and META work same as the ESP32.

Feb 20, 2026
* Lots of internal work, mostly for Pico. Reworked tasks to select to run on Core 0 or 1 in most cases (ESP32 & PICO). 
* Pico: Most changes are for Pico trying to get the BT keyboard working right.  Mostly there now, especially for the Rii i8+ BLE keyboard. The K380s still has lockups writing keys to TLV (aka flash storage area) but after a few reboots it occasionally works.  Once it does you can disconnect and reconnect as long as you do not reboot.  I think the TLV is left in a dirty state forcing a few pairing efforts to clean it up.
* Pico: Using Setup1() and Loop1() to run BT keyboard and a GPS Task on Core 1. Added New USE_CORE1 setting to move select tasks like BT keyboard and GPS to Core 1.  This helps avoid interruptions while scanning to connect and reconnect in the background. Not perfect yet, seems to eventually time out if no connection made and hang things.  Once connected seems solid.
* All EEPROM reads and writes now call central functions to handle .begin(), .commit() and .end().  This is an initial effort to prevent multiple tasks from hitting EEPROM at the same time and was part of the troubleshooting for the Pico TLV hangs.  Generally config_dirty=1 takes care of it but there are exceptions.
* Running touch in a task seems to work well for the GT911 i2c controller.  It does not work for the XPT2046 controller, possibly because it is sharing a SPI bus and TFT_eSPI library, even when on the same core.

Feb 18, 2026
* Added user assignable buttons.  Used in combination with BUTTON_ROWS you can assign specific buttons to the first few rows and limit the rows to 1-4 as desired. Each row has 4 assignable buttons.  Some users have 2 rows (thus 8 buttons).  With TOUCH_16 setting enabled, there is only 1 row of 16 so BUTTON_ROWS setting does not apply, but the button order still does.
* Added new Wiki page about assigning the buttons. https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/Touch-Button-Assignment

Feb 17, 2026
* Added Pico2W and TFT hardware info to the CPU Module Wiki Page
* FEATURE_LCD_BACKLIGHT_AUTO_DIM is turned on.   keyer_power_led pin set to 0 (disabled).
* New setting BACKLIGHT_TIMEOUT set to 360 sec.  Turns off the backlight GPIO pin as set in TFT_eSPI config.
* Ctrl-L and Long Press of Sidetone button now enable/disables backlight timeout feature, if it is on and is stored in EEPROM settings.  A message is posted on the display with each change.
* Updated BT Keyboard Keys Wiki page for Ctrl-L and a couple missing keys
* Fix beep-boop timing.
* Resized hi-res screen single row buttons from 60x60 to 86x86 with larger button font.
* Resized hi-res screens with larger CW text box font and 3 fewer rows.
* Added #define BUTTON_ROWS 2 which limits the number of button rows starting from row 1.  This is ignored when TOUCH_BUTTON_16 is enabled.  (Future idea - The next step is to create a config with 16 button slots and you can assign the 16 predefined buttons in any order.  If you only want to cycle through 2 rows of 4 buttons, make sure your top 8 buttons are listed in the first 8 slots.)

Here is a 320x480 screen with 3 rows and larger fonts and buttons.

<img width="604" height="404" alt="image" src="https://github.com/user-attachments/assets/0ceb6419-d7d3-4df0-a1a5-30c122869ac2" />

Feb 16, 2026
* New setting USE_KEY_PIN_INTERRUPTS.  It is automatically applied when FEATURE_MCP23017_EXPANDER is active. Separates Key/Paddle Pin interrupts functionality from a specific hardware platform.  When on, key state requests read a variable set by the interrupts. When off, uses direct pin polling.
* Moved all sidetone and beep/boop calls (tone(), noTone() and direct pin access) to common functions s_tone() and s_noTone() where hardware platform and OPTION_SIDETONE_DIGITAL_OUTPUT_NO_SQUARE_WAVE is accounted for in a central place.  Easier to add optional tone methods like sinewave output.
* Block compass and GPS while in TX to preserve CW dit/dah timing.  
* Pico: Add support for MCP23107 module.  When active, Port A0 and A1 are the paddles, A2 is the straight key.  An interrupt on a single pin is issued if those pins change, the entire Port state is read and the pin state variables are set. Same as the ESP32 except using standard Arduino functions.

Feb 15, 2026
* Pico: GPS and Compass now working.  Overall, this Pico build is just about working the same as a ESP32.  Performance is pretty good, I can detect the slightest delay every 1 sends, likely when the GPS is reading.  I want to put the GPS into a separate task.
* Pico: Sidetone buzzer working, needed to move to the RP2350B GPIO 42, GPIO 18 had PIO errors.  Was also missing several tone/noTone calls from previous mass edit errors. Now Fixed.
* Pico: BT Keyboard working better with modifier keys, was crashing when running in a task, now fixed. Running the BT in a task by default, lets the system run whether or not there is a keyboard, lets it reconnect without rebooting (needs more work on this).
* Pico: Tested on a Waveshare RP2350B W Plus  board on the same Waveshare 3.5" display.  Works fine.  This one I have extended pins so I can connect paddles, compass (i2 bus 0) and GPS (Serial2).  
* Pico: Default CPU speed is 150Mhz.  Can run at 176Mhz (Overclock). At 200Mhz Touch stops working. Probably have to adjust SPI bus speed lower.
* All: Several small fixes, status row icon tweak.  There are GPS serial config for invert, pin numbers, Test Mode (no GPS), reads from memory NMEA test data.

Now featuring a proper 320x480 resolution layout, GPS, compass, sidetone, and paddles working.

<img width="602" height="376" alt="image" src="https://github.com/user-attachments/assets/8f1dc89a-226a-481b-9150-383d23bdc1f5" />


Feb 13 2026
* Added Pico 2 W support.  BT/BLE feature can be turned on and you can get keystrokes, but it is not fully integrated yet so it is off for now.  Ctrl, Alt and Shift modifier keys are not implemented yet.  The touch and graphics seem to be working as the ESP32 was. Using the same TFT_eSPI library. Compile and runs under Arduino IDE. I have not put a buzzer on the sidetone pin or tested any IO pins yet.  A new Pico2W board is arriving tomorrow without preinstalled header pins so I can install extended length header pins and then plug test lead and peripherals as normal.  CW performance is untested but the screen and terminal response is good.
* Fixed a case where pressing Tune on screen blocked all touch buttons.
* Fixed up ability to turn on and off each feature (BT keyboard, Touch, GPS, Compass, TFT) cleanly.  They intermixed to some degree before.
* Numerous other small changes.  Running the 3.2" capacitive screen board with buttons in a task.
* When the Pico 2W has BT Keyboard enabled, it stores the address of the last used keyboard (and BLE type) in EEPROM along with the rest of the settings. The BLE Keyboard reconnects fast, no PIN required.  When configured for BT, it required you push the keyboard pairing connection upon loss of connection, but it reconnects fast with no PIN after that.  There is still plenty work to do for the BT keyboard. You cannot switch between BT and BLE (library restriction) so you must choose then reboot.  A special Touch key will be assigned to switch BT modes.
* Using a 3.5" Waveshare IL9488 TFT and XPT2046 touch controller.  The Pico 2 W board plugs into the socket pins on the back of the display unlike the EPS32 boards which have the CPU soldered on.  It took a long day to experimentally determine the touch cal parameters. The cal touch function returned wild numbers. The ESP32 Hoysond 3.5" TFT uses the XPT2046 also and its cal numbers are quite different.

In the picture below the one on the left is the Pico with 3.5" 320x480 resistive touchscreen.  The one on the upper right is an ESP32 3.2" 240x320 TFT with capacitive touch screen.  The lower right is the ESP32 1.9" 170x320 TFT, no touch.  It is in a 3D printed case.

<img width="1132" height="630" alt="image" src="https://github.com/user-attachments/assets/07de636a-16a0-4b13-af17-6353942f4ed9" />


<img width="726" height="590" alt="image" src="https://github.com/user-attachments/assets/3b94f17a-b05c-465e-97c1-3106359157bc" />

<img width="724" height="680" alt="image" src="https://github.com/user-attachments/assets/a45050d1-1030-4ebb-83ed-5df8083fd209" />


Feb 7 2026
* Reworked some minor parts of GPS update flagging, set system time when there is valid GPS time for future use.
* Fixed a major issue. When Touch was enabled, some characters typed on the BT keyboards were not sent out on CW.  2 fixes were applied.  
   *  1st problem was double dipping the queue.  Both BT and Touch were calling the same queue, latest one wins overwriting and thus losing the other character pulled.
   *  check_bt_keyboard() only processed 1 BT keystroke string to extract a character each time it was called.  When keyboard characters were typed too fast, the extra characters were presented but ignored. It now loops and processes all keystrokes available.
* Several unused files were deleted.
* Have been working on getting BT and BLE keyboards working on Pico 2 W.  It will pair and reconnect with both BT   and BLE keyboards.  BT needs more testing and there is 1 problem with the K380s BLE where it times out every 30 seconds on the Pico side due to a timer not stopping.  It reconnects on next keystroke but takes 3 seconds.  The original K3NG code compiled and ran (no display) on the Pico with few modifications required.  Plan is to port over the TFT, touch, expander, and GPS/Compass features to the original K3NG Keyer code base to run on the Pico 2 W.  Have to decide the best way to do that and test performance along the way.

Jan 29
* Rewrote the GPS data handling to simplify and add validation to manually entered grid square (Memory and Config file source). Applied concept of source where each validates its own data then calls process_gps() with its source ID.  The highest priority source that is not blank is chosen for the global grid square usage and display. The order is Memory->GPS->default grid from config file.  More complicated than the Declination version of this scheme.  Maybe in the future I will use the keyboard to collect the dec and grid directly and skip the memory storage step.
* CTRL-Y cycles through common baud rates.  The config file has the default but uses of precompiled images need a way to change the baud rate for their chosen device.   
* CTRL-F11 now programs memory 11 (per config file) and sets the grid as the global grid square.  If you do not want to use the manually entered grid and fall back to the GPS, then hit CTRL-F11 and just hit enter.  The now empty memory will cause a fallback to the next lower non-blank source. Handy for testing.  If there is no valid GPS output or connection, then it falls back again to the config file default if it is valid with 4-8 alphanumeric digits. So if the memory is blank, and you hit CTRL-Y to change the baud rate and force loss of GPS comms, it will cause the config file default to be used.  Same thing in opposite such as initial bootup and no GPS connected.  If no memory or GPS, then it just uses the default in the config file.
* Refer the keyboard command Wiki page for current assignments as some have moved in the last few builds.
* Did a full pin mapping for the 3.2" previously and today the 1.9" CPU and optimized the pin assignments, in most cases gained TX1 and TX2 PTT and key_line pins.
* Still have CTRL-F8 (display heading in window), CTRL-F9(Toggle 4 or 6-digit grid format in Memory 9), and CTRL-F10 (Toggle ignore GPS)
* Need to figure out how to calibrate the compass

Jan 28
* If the compass feature is enabled, **CTRL-F8** will raise a blue popup window with the computed heading displayed every 1 second.  Otherwise, the heading is displayed on the terminal every 5 seconds (for now). The compass value is not calibrated yet.   **CTRL-F8** and **ESC** will remove the window.  Since one of the uses of this keyer is to send beacon messages, this is useful when pointing a microwave dish.  Many GPS modules have a magnetometer so might as well use it.  No touch button assigned to this yet.

Jan 27
* Swapped out the MCP23017 library component with another library that uses Wire for i2c access.  This lets it play nice with the newly added i2c compass feature.  Certain boards need to use wire1 (bus 1) vs the default wire (bus 0) since the TP controllers on at least one touch display (3.2") grab bus 0 first.  See #define USE_WIRE1 below.
* The 3.2" capacitive touch display has only 3 unique GPIO pins available.  There are several more used for the SD card and pin 36 has a pullup resistor R3 and runs to U3 which is not installed (would be a XPT2046 resistive controller).  Much work was done to account for every pin and assign them to make things happy (some have no input pullup so cannot be used for paddles or straight key).  The Touch interrupt default is pin 21 via R25 which is not installed, this lets it be free to work as an I2C pin.
* Several GPS modules come with onboard compass and maybe accelerometers as these are often used in drones (BN220, some neo M8N and M10N modules for example). These use i2c.  GPS uses serial.  I added code to read the magnetometer x, y, and z, then print the computed heading on the serial terminal every 10 seconds.  I am thinking of displaying this in a popup window via a BT keyboard and/or using one of the touch buttons, maybe take over the M8 button, TBD
* New feature and options.h #defines are:
  * DECLINATION (14.5f) - This is your declination in decimal degrees.  It is converted to radians in the code and added to the computed heading.  +14.5degrees near Seattle, WA, USA.  Change it to your local value.
  * FEATURE_COMPASS - enables reading the i2c magnetometer.  Shares the i2c bus with the MCP23017 if enabled.
  * USE_WIRE1 // used to avoid conflict with i2c touch which grabs i2c bus 0 first.  Substitutes Wire1 for Wire in the code.

Jan 26
* Removed 1 icon from status bar and spaced out the remaining fields evenly.  The 8-digit grid square from a GPS can get quite wide for certain values like CN87ww44 due to proportional font used.
* Received and wired up an external serial GPS puck targeted to the drome market with i2c compass and temperature. Changed baud to 38400 and it worked.  I plan to get the i2c running on it to collect temperature and the magnetic heading (maybe use memory 12 to store the offset (declination) for true north for pointing dish on a tripod.  Details on the wiring are at https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/External-Serial-GPS-with-Compass

https://www.amazon.com/dp/B08NY9JSZ3

<img width="780" height="500" alt="image" src="https://github.com/user-attachments/assets/38f3b437-8d34-40b1-a5b9-4e1bde73ad76" />


Jan 25
* Added code for GPS NMEA strings to process grid square to 8 places.  Only first 4 or 6 places are copied into MemoryX (X=9 by default).  All 8 are displayed in the status row.  A single beep is issued when the grid square changes.  The last grid used is retained on display after loss of GPS connection.  
* NMEA time (hr:min:sec) is displayed in status row.  If no valid time at startup (00:00:00), or loss of connection > 5 seconds, the time displayed is turned grey.  Valid time is yellow.  It should update every 1 second from $GPRMC messages arriving every 1 second from a GPS.  If time is grey, then the grid square value is the last value seen and may be incorrect if you move.
* New settings in _keyer_features_and_options_esp32_dev.h_ control the GPS feature

       #define FEATURE_GPS  // if enabled and not GPS, use DEFAULT_GRID = "" and supply memory 9 with a grid manually.
       #define GPS_BAUD_RATE 4800    // for the hardware serial port for GPS connection if used.
       #define GPS_SERIAL_INVERT 1   // invert the RX_pin signal if needed.  Common if connecting without buffers.
       //#define GPS_TEST  // uses nmea.h to provide simulated NMEA for CN87 or EM10 grids
       #define DEFAULT_GRID "CN87ts" 

* The GPS hardware serial RX pin is defined in _keyer_pin_settings_esp32_dev_.  Note this serail RX pin cannot be relocated to a port expander.

       #define GPS_RX_PIN      35 // will conflict with NCP23017 if used     

* There is a new file _nmea.h_ that has some NMEA strings for time and location in grids EM10 and CN87 for testing without a GPS source.  Set #define GPS_TEST to enable it.  It is read once at startup.
* New components for GPS added.   TimeLib and TinyGPSPlus-ESP32 are Arduino libraries with a CMakeLists.txt added.  You can copy them as-is to your Arduino/libraries folder if compile this under Arduini IDE.

<img width="627" height="385" alt="image" src="https://github.com/user-attachments/assets/da19e558-d734-4327-8b30-68130b4608d2" />


Jan 24
* Ctrl-F10 set ignore_gps flag (saved in EEPROM) as well as clear status row. Will not update memory and status row until toggled off.
* Added grid square (FEATURE_GPS) to config (DEFAULT_GRID) and on status row, stores config or future GPS into configured memory (GRID_MEMORY) and config EEPROM.  Populate memory when a valid GPS grid square is available (if ignore_GPS is not set).
* Ctrl-F9 toggles 4 or 6 grid square digit format when storing GPS/Config sourced Grid into memory
* Ctrl-F10 clears grid in status row and will not populate grid memory on boot.  Sets ignore_gps in EEPROM.
* Added GREEN Transmitter # to status row.  Changes color to RED when TX is disabled.
* Status row has YELLOW color 00:00:00 placeholder for future GPS time.  It is turned GREY when no valid time source is available.
![20260124_163635](https://github.com/user-attachments/assets/2c64a676-8275-4ddc-841c-c8499e8ec64c)

Jan 12
* Merged relevant changes from the main K3NG repo added after 2022.  These are relatively small adding Polish CW training and several WINKEY fixes.  Most other changes in the last 4 years are related to Pico or Teensy MIDI.  I have deleted all non-ESP32 related files though in theory all original hardware .h files could be added back again and this repo run on non-ESP32 hardware.  This is because all ESP32 related changes use #define like all other hardware.  Since most of what I added in this repo is ESP32 related, there is not much sense for someone to use this repo in lieu of the original repo.
* Assigned all keys to something useful.  Fixed up some button redraw issues and other screen artifacts. 
  - PTTe is now Tx Enable/Disable - highlighted when disabled.  Ctl-I on keyboard.
  - Wait is now Pause - Tab on keyboard
  - Added Tx Select (Tx#1/2) to swap PTT and TX_Key lines between 2 transmitters.  Can be extended to the 6 supported by the keyer if you have the GPIO pins.
  - Tone - Sidetone Off/Paddles Only/On, Ctl-O on keyboard
  - Tune - Tune ON and Off, Ctl-T on keyboard.
* All version hardware images are updated, displays Jan 12, 2026 on bootup screen.

The 320x480 has 1 panel of 16 keys configured.

<img width="567" height="375" alt="image" src="https://github.com/user-attachments/assets/8f99c474-d7e4-477b-8739-13284087310c" />

The 240x320 version has the same 16 keys in 4 panels.

<img width="627" height="385" alt="image" src="https://github.com/user-attachments/assets/d504d159-54ea-40c5-aeb7-b6c4f5a61116" />


Jan 10
* Changing some hardware related settings to have generic #define separating better the features of a particular display as many displays available often use the same parts and resolutions in different combinations.  Examples are GT911 or XPT2046 touch controller, 240x320 vs 320x480 resolution, panel of 16 touch buttons vs rotating single rows of buttons.  Added #define RES_320_480.  
* Added a new display definition for a ESP32-3248S05C clone.  Has 320x480, 3.5", GT911 capacitive touch.   Pin 21 is free to use, resistor R25 is not installed isolating it from touch controller INT pin.  Added #define TFT_320x480_CAP_LCD.


Jan 2
* Added main.ino file.  This is a mostly empty shim file with setup() and loop() that point to the main.cpp equivalent functions so that you can easily use Arduino IDE and not have to rename the main.cpp.  I use a CMake build flag to set a ESP-IDF only variable to reconfigure main.cpp as needed.
* Extended the button system to add a single 16 button panel, 2 rows of 8, no Fx keys.  Sue TOUCH_BUTTON_16 to turn this one.  IT is default for the 3.5".  A 4.3" capacitive screen would look really nice and make the buttons a bit bigger.  With a larger screen I would likely replace the blue popup windows with a dedicated smaller message box under the main SCW text box, which I would reduce to 3 or 4 rows.

Here is the 3.2" with 4 rows of 4 assignable keys.

![20251226_024142](https://github.com/user-attachments/assets/50d8700e-1837-49a1-adbb-ce4abff10a45)

Here is the 3.5" with the same key configuration.  Lots of extra space for more buttons (2 rows of 8).  A message box could replace the bottom row.

![20260103_003452](https://github.com/user-attachments/assets/ba315b19-0779-4dc6-9dfa-8274a9a7c919)

Now here is the 3.5" with 16 keys.

![20260103_004828](https://github.com/user-attachments/assets/7b24fe12-2dd9-4baa-9649-87de83ece8b5)


Jan 1, 2026
* Moved most button actions into their own functions. Process_buttons() now just calls a function assigned to a 'key'. A button is the onscreen touch graphic and touch zone.  A 'key' is a role assigned to a button.  Since there are many possible rows, many key are assigned to the same button object but assigned to unique rows.  The current row determines what keys takes results from a button.
* Added a 3rd row and assigned meaningful roles to the keys in each row.  Looking for feedback on what the best key assignments might be. A couple of them just pop up a test window and test text.  These could be any role, or used to show something useful, TBD.  It is very easy to assign a key to any keyboard command.

Dec 31 
* Moved most button state info into an array of structure making it easier to track state across multiple rows and easier to add more buttons.  Soem items include hold, text on and off, 
* Likely to move more button properties into the structures - coordinates, colors, to help keep track of them all.  
* Able to have multiple buttons highlighted if appropriate across multiple rows for long duration ops.  
* More consistent usage experience such as tap main window to ESC from a popup or most any function.
* Better control of what buttons are allowed while certain other buttons are in hold, and ability to operate exclusively.
* Began to implement the long press capability starting with memory keys.  M1 plays Memory 1 once.  Long press and it will highlight and repeat until canceled with main window tap. (Same at F1 and ALT-F1 on keyboard). 
* Current Button assignments are for testing only and will be moved, new ones added.

Dec 30
* Made a few changes.  vTaskDelay(0) replaces mydelay(0).  These serve to reset the task WDT.  
* Fixed up some #define boundaries such as making things compile when #define BT_KEYBOARD, TOUCH, and MCP23017 are switched off.  This came about today because I tested all 4 board models compiled under Arduino 2.3.7 with ESP32 Arduino 3.3.4 package.  It all works except for MCP2307 which needs to swap out to an Arduino compatible library, and only the Rii i8+ BLE keyboard works, no pairing code required, though it will not reconnect, a reboot is always required if connection is lost.  Created a new WIKI page describing the changes I made to compile with Arduino IDE.  I have not tested this in a clean install environment, just ran it in the current folders. See https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/Building-the-project-with-Arduino-IDE for more.
* Precompiled images created for all boards.
* One of the touch calibration methods for TFT_eSPI (the 3.5") uses SPIFFS partition to store the cal data file.  2 SPIFFS partitions are created. In the future these will be used for icon and custom font storage, and possible config data.
* Fixed Task WDT timeout (at 5sec) when slow entering serial terminal commands after 1st char for commands with > 1 char (aka \Wxx).

Dec 29 - Tried to run the button check function as a parallel task on the 3.5" Hoysond to improve touch responsiveness as seen on the 3.2" display boards but it gets task WDT timeouts doing SPI bus ops.  This is because the touch and display share the SPI bus on the 3.5" and the touch portion of the library appears to not lock the SPI bus colliding with display updates.  If you pin the task to the same core as the main loop then it won't get WDT timeouts but offered no benefit either.  Would need to do a proper mutex implementation in the TFT_eSPI lib to resolve this.  Too much effort so not running touch in a task on this board.

Changed the Z pressure value for the resistive touch controller and seems a decent compromise.  The 3.2" uses a capacitive touch panel and the controller is on I2C bus so the screen and touch run independently, therefor running touch in a separate task works well.

2 SPIFFS partitions are created.  One of the optional touch calibration methods stores the cal data in file on a partition.  It can also be used for Future icons, custom fonts, and config data.

Dec 28 - Received a Hoysond 3.5" so I can test it locally.  Got touch working properly after adding calibration methods and setup data to the startup.  There are #defines to choose among several options.  Default is to use the cal data I measured which is likely good enough for most users.  

I was testing macros and found a systemic issue around how memories are used internally vs displayed externally.  The inconsistences accepting 1 or 2 digits to play are only partially fixed by raising the memory number limit from 10 to 12.  There are 2 methods to display the stored memory - as 1-10 (vs 0-9).  One is to add +1 to each.  Another is to ad +10 to 0 and leave 1-9 alone.  Both methods are in use causing issues that show up when linking memories with macros (\Ixx command).  In other spots there is byte calculation 'memory-1' which when memory=0 results in unsigned 255 (or -1 signed) which is an invalid EEPROM memory location value.   For now, you can only play, and insert (\I), memories 1-9 from the serial terminal.  A keyboard can use F10, F11, F12.


Dec 26, 2025 - Assigned the first 5 buttons.  They will move around as more buttons are built. The ones with the highest estimated usage will land on the 1st and 2nd rows.
 - M1 repeat (M1-R, keyboard ALT-F1) to Button #1
 - List Memories (MEM) to Button #2 per below
 - WPM UP (W-U, keyboard left cursor key) to Button #3
 - WPM Down (W-D, keyboard right cursor key) to Button #4
 - Pause/Resume (WAIT/RES, keyboard TAB) in label
 - Buttons 6-8 are test text in a popup window

For buttons that toggle state like MEM. WAIT, and M1-R, the button colors invert while active until canceled.  M1-R is seen below.  The button background is actually solid white, not a light blue hatch.

<img width="876" height="581" alt="image" src="https://github.com/user-attachments/assets/b7e8af49-dc91-474f-858e-2c8e905325bf" />

Buttons can add keyboard equivalent keystroke values to the bt_keyboard() queue (check_bt_keyboard() calls check_ps2_keyboard()).  Pressing the Text Window area cancels popup windows and CW memory sending using 'ESC' in the PS2 keyboard's keystroke queue. This makes it easy to duplicate most any single-key keyboard commands.  Vertical scrolling with item select is in the near future.

Rewrote the button event handler to run in a task separate of process_butttons(). Added 4 levels of press timer duration.  Button event info now stored in an array structure.  More responsive to breaking off a memory sending CW.

I updated the 3.5" TFT, Text LCD, and the 1.9” image files.  All now use interrupts on the local keyer GPIO pins.  Sending a memory, the 
 1.	Text LCD  maxes out at 36WPM.   Don’t have a paddle hooked up to this one.  Likely due to the slow I2C display controller.
 2.	The 3.2” sounds like it works up to 45WPM.  Uses high speed SPI for the display and I2C for the touch controller and port expander.
 3.	The 1.9” sounds proper at 50WPM. Uses SPI.  No Touch
 4.	3.5” max speed ??? – Waiting for user test.  No port expander.

If I could get rid of the audio pin conflict warning messages printed to the serial terminal, it might go even faster.  It takes time to write those long sentences after each dash and dot out the serial port.

Dec 24, 2025 - More dev on Touch buttons.  Tapping any button pops up a blue text window with text wrap enabled.  Tap the text box to clear the window.  Added a repeat mechanism - tap the same key and the window stays up with new text.  Future features planned include vertical scroll and item select.  For now, each tap of the 'MEM' button cycles through the 10 memories displaying their contents.  Tap window to exit. Plan is to enable displayed memory to be sent, and last memory selected should be remembered.  

<img width="827" height="539" alt="image" src="https://github.com/user-attachments/assets/03424ddb-dbbe-47bb-a422-b91aca759cc7" />

I have started with 2 rows of 4 assignable buttons.  The row is changed by tapping the F'x' key, where x is the current row number.  Likely have more rows.   Need to decide what the roles to assign to each button will be.  The main idea is to do the most used actions that a keyboard cannot do, or to make this useful in the field without a keyboard or terminal.  The BT keyboard will still be useful for some config changes, but hopefully most normal field use won't require a keyboard.

Raised WPM max limit to 50WPM.  The port expander version won't reach this accurately, but local GPIO should.  More testing and some optimization where possible to come.

Dec 17, 2025 - The Paddle and Straight Key IO pins used on the MCP23017 Port Expander, and now also the local GPIO pins, are using interrupts for better performance.  The main program simply looks at a state variable set by the interrupts eliminating IO polling time.  Raised the max WPM rate to 42WPM. The local IO pins can do better than 50WPM.  More testing to come on the max for each configuration. 
            
Nov 28, 2025 - Enabled touch on 5 buttons (per row) on lower unused part of the 3.2" display.  This capacitive touch screen is an ESP32-2432S032C-I clone using a GT911 touch controller. The TFT_eSPI library looks for a SPI touch controller which is used for resistive display versions such as the 3.5" which I have a build for here. It needed to be initialized as I2C bus #1 despite it using pins 21 and 22 because the touch library is using pins 33 and 32 and using I2C bus #0.  When Button #1 is pressed, a blue popup window is presented over the CW text scroll area with some test text in it.  After a few seconds, it goes away and the CW text is redrawn.  This window mechanism will be used for future features like help, menus, grid and callsign input, viewing memory contents, activating memories without a keyboard, etc.  Some of these are what a physical button can do if enabled today in the code, now can be touch.   

<img width="1146" height="610" alt="image" src="https://github.com/user-attachments/assets/b4512298-544b-4bc3-94d5-6bd83fdc7d14" />

Additionally I now can scale the status bar for higher res screens and is now done on the 3.5" 320x480 display.  I also populated the repo here with the complete components content as used in my builds so you do not need to hunt them down. The libraries folder is not used and is a carry over from the original project and some of them may be moved to components when needed to enable certain features in the future like PS2 keyboard.  It will eventually go away.

Nov 24, 2025 - Added support for 16 pin MCP23017 I2C port expansion board.  The larger display boards have very few external IO pins.  The MCP23017 connects via I2C and gives you 16 IO ports.  The program used polling for the paddles. I replaced the polling with an interrupt routine to eliminate time consuming polling over the I2C bus.  Both Paddles and straight key work.   I was able to move the top WPM speed limit up to 40WPM, maybe more.   

Added some code to make display size scaling easier.  The 3.5" display is a 320x480.  It is set up with 30 chars per line, 5 lines, and a larger size status bar and larger font.   Deleted many .h config files for non-esp32 boards as they will never compile under esp-idf.

Nov 17, 2025 - No feature changes but much behind the scenes to setup for easy adaption to future larger or different geometry screen sizes.  Faster CW text scrolling.  Looking into using viewports (aka windows) to place current pop-up messages and eliminate the slow screen redraws.  This also paves the way for future info screens like memory contents, memory editing, and proper graphics scrolling in a window that won't affect the surrounds, can just use text wrap.  This should improve CPU perf a bit and look a lot better.  The Sidetone line is now set to active Low on request (for now).  

There are 4 screen display models in the #defines. The M5Stack does not work yet, still working on it.  The other 3 are all good.  This one display setting (DISPLAY_TYPE) is passed up to the top level (project) CMakeLists.txt and is set ot CONFIG_DISPLAY_MODEL.  That controls the library choice of User_Settings.h for each display type and copying the bin files to the right folder at the end of a compile.

Improved the startup screen sequence and text placement.  Pairing screen is hard to miss now.

Nov 10, 2025 - Updated CMakeLists.txt files (project and main) to search for DISPLAY_TYPE type in keyer_features_and_options_esp32_dev.h and include the correct #define and also add the DISPLAY_TYPE as a subfolder under precompiled_image folder.  Now the latest .bin files for each display model are copied every time I do a build for that display model.  See the new Wiki page https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/Select-Display-Type-for-Build

Minor changes to clear out the line before printing a status message on the screen at startup (No BT keyboard, Pairing Code XXXXXX, etc).

Nov 10, 2025 - Removed bt_keyboard check and main_loop from tasks.  Created bt_keyboard_read() and bt_keyboard_available() to mirror the keyboard.read() and keyboard.available() functions.  Performance appears to be good with no dropped dits or dahs up to 31WPM on the text i2c LCD.  Limits are set at 30WPM.   I also changes teh sdkconfig to use 240MHz CPU and 80Mhz with QIO for memory (vs the stock 160 and 40 DIO).

I forked the TFT_eSPI library so it can be sync'd to the original when needed. This preserves my customized User_Setup_Select.h file which points to custom User_Setup.h files in a folder under /main.  One for the 1.9" TFT, the other for the 3.2" TFT.  https://github.com/K7MDL2/TFT_eSPI

The K380 BT Classic keyboard works great.  The BLE keyboards not as well, still digging into why.  No keyboard works when compiled under Arduino yet.  Both are running arduino_esp32 3.3.3 library.   See the open issues for status.

Nov 7, 2022 - Now the same code will compile under esp-idf (v5.5.1) and Arduino IDE (2.3.6).  Just change main.cpp to main.ino.   As of today, the precompiled file set is for the text LCD i2c display and compiled under esp-idf so all 3 keyboards will work.

See https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/issues/2 for what works and what does not.  Bascially on the Rii i8+ mini keyboard works under Arduino as of today, but does reconnect.  Under esp-idf, all work, the K380s wont reconnect, the K380 and Rii i8+ do.  

Below are the 3 displays that I have setup and tested on ESP32.  For the TFT displays, you mst also edit the TFTR_eSPI library file User_Setup_Select.h to point to one of the 2 TFt setup files located in main/TFT_e_SPI_Custom_Config folder.  These are preconfigured files for each display.

    //#define FEATURE_LCD_LIQUIDCRYSTAL_I2C   // for K7MDL version on ESP32-WROOM32 using esp-idf, tested on pins 21/22 i2c pins and a 4x20 display
    // *** In Arduino IDE, for these 2 TFT displays, you must edit libraries TFT_eSPI/User_Setup_Select.h to point to the matching User_Setup.h ***
    //#define FEATURE_IDEASPARK_LCD             // K7MDL version on ESP32-WROOM with onboard 1.9" 320x170 color LCD graphics display, uses SPI bus
    #define FEATURE_TFT7789_3_2inch_240x320_LCD   // K7MDL version on ESP32-WROOM with onboard 3.2" DIYMalls ST7789 240x320 color LCD graphics display, uses SPI bus

Nov 3, 2025 - With minor code change and reconfigured pin assignments I have a 3.2" st7789 320x240 TFT capcitive touchscreen display running.  I plan to try to get touch going next.  I want to add touch buttons to the lower part of the display.  Upsizing from 1.9" to 3.2" made the same fonts 50% larger, now the same size as the text LCD.   It also magnified the gaps between letters when using a proportional font with fixed spacing.  The stock code counts columns for scrolling the CCW text area.  I switched to a fixed font for the CW text box.  You get 5 lines of 20 characters each.

<img width="1772" height="2475" alt="image" src="https://github.com/user-attachments/assets/70634f97-0844-4e28-b2f2-c513508bc318" />

Nov 2, 2025 - Now have a 1.9" Color TFT display working.  Uses st7789 and is bright and sharp.  I have it configures for 5 lines at 17 characters per line.  I added Wiki page for details on how I configured this in the project.  I took a lot of trial and error. https://github.com/K7MDL2/K3NG_Keyer_ESP32_BT_Keyboard/wiki/Color-TFT-Display-Info

<img width="1067" height="601" alt="image" src="https://github.com/user-attachments/assets/2773d19a-17c4-4a90-83e8-cc4be92991ab" />

There is a status bar with BT connection, Pause, TX/TX, Keyer mode, grid square (hard coded for now) and WPM rate. 

<img width="447" height="252" alt="image" src="https://github.com/user-attachments/assets/2ff16fb4-11a8-4e83-a45c-eaaef0f9fdd8" />

Update Oct 30, 2025.  Now have a 4 lne by 20 column LCD working.  Display is connected on pins I2C pins 21 and 22 driving a Hitachi 44780 compatible display.  Uses the LCD class structure so can swap in different libraries for different devices.

Update: Oct 29, 2025:  This is fully functional for the features I have defined.  Tested 3 BT keyboards.  The K380s is a BLE keyboard and currently does not reconnect so it requires you to pair it each connection for now.  All keys for the equivalent PS2 keyboard are assigned.  See Wiki pages.

This requires certain settings.

There are 2 relevant bugs.  
https://github.com/espressif/esp-idf/issues/15379  - BLE-HID-Device Re-Connection not working with the esp_hid_host (unresolved)
https://github.com/espressif/esp-idf/issues/12401  - HID Host fails to connect to a BLE keyboard (solved - see details of settings required)

These config values must be changed:
   
    #define CONFIG_BT_GATTC_NOTIF_REG_MAX 64  //needed for K380s BLE keyboard 
    #define CONFIG_BT_SMP_MAX_BONDS 40
    #define BTA_GATTC_CONN_MAX  64
