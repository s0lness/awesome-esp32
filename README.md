# awesome-esp32

Tiny computers are having a moment online, I figured making a list of cool projects people have built using the ESP32 chip would encourage folks to continue tinkering.

The ESP32 is a microcontroller and many packaged devices use it, such as Waveshare and LilyGO boards, M5Stack units, and shipped products like the Ulanzi pixel clock. The projects will state on which of these devices it runs to facilitate discoverability.

The document is organized like this:
- **Applications** are things people built and run;
- **Tools, utilities & libraries** is what you build them with.
- each entry ends with the device it runs on, in backticks, spelled as [devices.md](devices.md) spells it. Search that name and you get every project for the hardware you own.
- a handful of projects have no single device: they run on dozens of boards, or on a bare ESP32 plus parts you pick yourself. Those end with nothing, and [devices.md](devices.md) says what each one takes.

If you're getting started and wonder which device to get, the list of devices used in the repo is laid out in [devices.md](devices.md). 

This is a collaborative project, if you've built something cool see [CONTRIBUTING.md](CONTRIBUTING.md) and make a PR. I've also listed some ideas in [ideas/ideas.md](ideas/ideas.md).

## Guides

- [ESP32 development practices](guides/esp32-practices.md) - Board-agnostic lessons pulled from every listed project, each cited to the one that learned it: choosing a stack, holding a board matrix, memory discipline, watchdogs, OTA, connectivity, power.
- [Waveshare AMOLED 1.8 guide](guides/waveshare-amoled-18.md) - Field notes for the Waveshare ESP32-S3-Touch-AMOLED-1.8, measured on real hardware: pin map, CO5300 panel, touch, IMU, audio codec, power and battery, and a condensed do-not list.

Elsewhere, write-ups by @ardchain posted as threads on X (third-party, not repo documents, and X may show a login wall if you have no account):

- [Learn ESP32 from zero in one evening](https://x.com/ardchain/status/2087213058800099724) - Beginner path from nothing: install the toolchain, blink an external LED, add a button, then serve a Wi-Fi web page.
- [Give your ESP32 eyes: camera, local vision, and reactions](https://x.com/ardchain/status/2089396488656818438) - Camera boards, running vision on the device, and turning a detection into an action with debouncing and confidence thresholds.
- [Your $8 Gateway to Local AI: The ESP32 Masterclass](https://x.com/ardchain/status/2081775980650139929) - Splitting small local models across several ESP32-S3 nodes, with I2S microphone capture and execution over BLE.

## Applications

### Companions

- [chat-stick](https://github.com/steveruizok/chat-stick) - Hold-to-talk voice interface to Gemini Live, with persistent timers, server-side tools and OTA updates, running on either an M5StickS3 or a Waveshare ESP32-S3-Touch-AMOLED-1.8. ([demo](https://x.com/steveruizok/status/2081132808341176405)) `M5StickS3` or `Waveshare ESP32-S3-Touch-AMOLED-1.8`
- [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) - MCP-based AI chatbot firmware powering a whole ecosystem of talking desk companions, across dozens of boards it lists itself.
- [pixelcat](https://github.com/toddsherman/pixelcat) - Tamagotchi-style pixel cat on a Waveshare ESP32-S3-Touch-AMOLED-1.8 that learns your schedule, reacts to touch and sound, and can never irrecoverably die. ([demo](https://x.com/tdd/status/2088804262646288883)) `Waveshare ESP32-S3-Touch-AMOLED-1.8`
- [pocket-pet](https://github.com/frolic/pocket-pet) - Pocket-Pikachu-style virtual-pet watch on a Waveshare ESP32-S3-Touch-AMOLED-2.06: a pixel pet roams a grass field, counts your real steps, sleeps with the screen, and levels up as you walk. `Waveshare ESP32-S3-Touch-AMOLED-2.06`
- [InkSight](https://github.com/datascale-ai/inksight) - E-paper desk companion built from an ESP32-C3 board and a 4.2-inch panel: 24 display modes (weather, poetry, habit tracking), a community mode marketplace, and browser-based flashing.
- [ESP32 Codex Agent Device](https://github.com/mso96/ESP32-Codex-agent-device) - Physical Codex task-status companion for a Waveshare ESP32-S3-Touch-AMOLED-1.8, with lifecycle tracking, runtime and token metrics, and a procedural avatar. ([demo](https://github.com/mso96/ESP32-Codex-agent-device/blob/main/docs/hardware-demo.jpg)) `Waveshare ESP32-S3-Touch-AMOLED-1.8`
- [Vibe Watch](https://github.com/GOROman/vibewatch) - Wrist-worn M5Stack StopWatch controller for parallel AI coding agents, with physical approve/reject, haptics, and BLE HID. ([demo](https://x.com/GOROman/status/2094369107781283991)) `M5Stack StopWatch`
- [esp32-ai TinyPoems](https://github.com/jeonghopark/esp32-ai) - Runs a tiny poem language model locally on an M5Stack StickS3 and displays generated poems on its LCD. `M5StickS3`
- [Codex Microphone](https://github.com/seichris/codex-microphone) - Physical Codex Desktop attention inbox and privacy-gated USB or paired Wi-Fi microphone companion for a Waveshare ESP32-S3-Touch-AMOLED-2.06. ([demo](https://github.com/seichris/codex-microphone/blob/main/docs/codex-mic-github.jpg)) `Waveshare ESP32-S3-Touch-AMOLED-2.06`
- [Code Familiar](https://github.com/rcostache230/code-familiar) - Round-screen desk companion for Codex and Claude Code that shows task activity, permission requests, usage windows, and recent events through a local macOS bridge. ([demo](https://github.com/rcostache230/code-familiar/blob/main/design/audit/01-physical-portal-v1.png)) `Waveshare ESP32-S3-Touch-AMOLED-1.75`
- [claude-smalltv-pets](https://github.com/kkarkos/claude-smalltv-pets) - Desk pet for Claude Code: one procedurally drawn pixel pet per session showing what it is doing, subagents as helper pets, and permission prompts allowed or denied with the touch pad, flashed over the stock firmware's Wi-Fi update page. ([demo](https://github.com/user-attachments/assets/a812b381-71ca-40db-b9f0-6ca0a5309504)) `GeekMagic SmallTV Pro`
- [Chaya2MQTT](https://github.com/EyJunge1/chaya2mqtt) - Long-distance heart pairing over MQTT: press the button on one Waveshare e-paper board and a red heart appears on the other's, with RX/TX counts and browser flashing. ([demo](https://github.com/EyJunge1/chaya2mqtt/blob/main/.github/pics/front.jpg)) `Waveshare ESP32-S3-ePaper-1.54G`
- [VibeBuddy](https://github.com/second-state/vibebuddy) - Desk pet for Codex, Claude Code, OpenCode, GitHub Copilot CLI, Pi and GitHub Actions: stacked task cards showing how long each agent has been in its state, a short spoken line when one needs input, finishes or fails, a Pomodoro timer that runs on the box, and a macOS or Linux companion app that connects the agent hooks and updates the firmware. ([demo](https://www.youtube.com/watch?v=lLEFGSrcwDA)) `VibeBuddy`
- [VibeKeys](https://github.com/second-state/vibekeys_firmware) - Rust firmware for an AI coding keypad: keys that act as a Bluetooth keyboard for Claude Code, push-to-talk voice typing through a Whisper service you configure, a status list of every running agent session on the LCD, and a remote mode that mirrors and drives a live agent terminal over MQTT. ([demo](https://www.youtube.com/watch?v=zwyKeRirJW0)) `VibeKeys Max`
- [esp32-thinks](https://github.com/raullenchai/esp32-thinks) - Voice assistant firmware that wakes on "Hi, ESP" or a push-to-talk knob and speaks answers from any OpenAI-compatible speech-to-text, chat and text-to-speech endpoints. ([demo](https://x.com/Raullen/status/2110821744684814745)) `SenseCAP Watcher W1-B`
- [k10-delta](https://github.com/Jacobcdsmith/k10-delta) - Self-modifying autonomous agent living on a UNIHIKER K10: a host cognition loop rewrites its own Python at runtime behind AST-validated safety gates and drives the device's display, LEDs, sensors, and speaker over MCP. `UNIHIKER K10`
- [AI State Dock](https://github.com/51909058-cpu/ai-state-dock) - Touchscreen desk companion that shows up to four coding agents as roommates in a Windows-rendered scene and lets you tap each one to check its status. ([demo](https://51909058-cpu.github.io/ai-state-dock/media/prototype.mp4))

### Displays & ambient

- [awtrix3](https://github.com/Blueforcer/awtrix3) - Turns an Ulanzi Smart Pixel Clock TC001 into a scriptable smart display with a large community of apps. `Ulanzi Smart Pixel Clock TC001`
- [HomePoint](https://github.com/sieren/HomePoint) - Switches MQTT and HomeKit devices from a small screen, shipped as prebuilt binaries for a generic ESP32 module or an M5Stack.
- [esp32-lvgl-watchface](https://github.com/fbiego/esp32-lvgl-watchface) - Renders smartwatch binary watchfaces on any board carrying a 240x240 LVGL screen, with a converter that turns watchface files into compilable code. ([demo](https://www.youtube.com/watch?v=lvRsTp9v6_k))
- [OpenEPaperLink](https://github.com/OpenEPaperLink/OpenEPaperLink) - Repurposes electronic shelf labels into a wireless e-paper display network with an ESP32 access point.
- [trmnl firmware](https://github.com/usetrmnl/firmware) - Firmware behind the TRMNL e-ink dashboard, an ESP32-C3 driving a battery-friendly plugin ecosystem. `TRMNL`
- [esp32-vertical-card-compass](https://github.com/austinbirch/esp32-vertical-card-compass) - Simulates an aviation vertical-card magnetic compass on an M5Stack CoreS3: the card swings, overshoots, and reproduces the real instrument's errors. ([demo](https://x.com/austinbirch/status/2086535581773828169)) `M5Stack CoreS3`
- [stripe-business-metrics-monitor](https://github.com/cosjef/stripe-business-metrics-monitor) - Desk display for a Stripe subscription business, rotating eight screens of MRR and its 30-day trend, signup pace, ARPU compared across joining and leaving cohorts, and failed payments with the revenue at risk. `Waveshare ESP32-C6-Touch-AMOLED-2.16`
- [bird-feeder-esp32](https://github.com/iammartinj/bird-feeder-esp32) - A window onto a garden bird feeder where eleven kinds of visitor come and go through the day: the feeder hangs as a damped pendulum that every landing sets swinging, the branch above it bends in the wind, each bird's size comes from a depth map of the photograph, and the light follows the real-time clock from morning to night and autumn to winter. ([demo](https://github.com/iammartinj/bird-feeder-esp32/blob/main/docs/on-the-board-clip.webp)) `Waveshare ESP32-S3-Touch-AMOLED-1.8`
- [AI Monitor](https://github.com/tobymarks/esp32-ai-monitor) - Desk display for Claude, ChatGPT, Gemini, GitHub Copilot, Cursor and Antigravity usage limits, shown as rings or bars with reset countdowns and fed over USB serial by a macOS (or beta Windows) companion app that also flashes the firmware. ([demo](https://tobymarks.github.io/esp32-ai-monitor/assets/display-chatgpt-front.jpg)) `Sunton ESP32-2432S028R`
- [esp_busy_tag](https://github.com/khlebobul/esp_busy_tag) - Open-source Busy Tag alternative that shows a FREE/BUSY/MEETING availability sign full-screen, switched with the onboard button or driven from a computer over USB serial, with a printable table dock. `Waveshare ESP32-S3-Touch-AMOLED-1.8`
- [esp-notify](https://github.com/fkhadra/esp-notify) - Desk status monitor that polls GitHub, Cloudflare, Tailscale, Anthropic and OpenAI status pages, shows the worst severity on an RGB LED, and displays notifications pushed over HTTP. ([demo](https://github.com/fkhadra/esp-notify/blob/main/docs/images/status-list.jpg)) `Waveshare ESP32-C6-LCD-1.47`
- [linuxcnc-wireless-display](https://github.com/DominicZe-DZ/linuxcnc-wireless-display) - Round display that sits next to a CNC mill and shows spindle RPM, feed, DRO and machine state from LinuxCNC over Wi-Fi, read-only by default, with signed OTA updates served by the LinuxCNC PC. ([demo](https://www.youtube.com/watch?v=hc-3DxGRdGc)) `Waveshare ESP32-S3-Touch-LCD-2.8C`
- [Rotating Flower](https://github.com/dalaofei1154/rotating-flower) - The petals of this 3D-printed daisy spin while Codex works, and the pot lights up when Codex needs your input. ([demo](https://github.com/user-attachments/assets/f6ea34b5-76c4-4571-9aa7-4811f79ccf80))

### Play

- [tinydraw](https://github.com/aliceisjustplaying/tinydraw) - Finger-drawing app for the Waveshare ESP32-S3-Touch-AMOLED-1.8 and RP2350-Touch-AMOLED-1.8, with variable-width ink, zoom, undo, and SVG/PNG export. ([demo](https://x.com/aliceisplaying/status/2087153749240217805)) `Waveshare ESP32-S3-Touch-AMOLED-1.8` or `Waveshare RP2350-Touch-AMOLED-1.8`
- [infinite-golf](https://github.com/MikeWilson/infinite-golf) - Procedurally generated mini-golf on a Waveshare ESP32-S3-Touch-AMOLED-1.8; you physically swing the device and the IMU measures the shot. ([demo](https://x.com/mk_wlsn/status/2087389762042958242)) `Waveshare ESP32-S3-Touch-AMOLED-1.8`
- [esp32-gameos](https://github.com/MikeWilson/esp32-gameos) - A handheld gaming OS for the Waveshare ESP32-S3-Touch-AMOLED-1.8: launcher plus six fully procedural games at 60 fps, no engine, no asset files. ([demo](https://x.com/mk_wlsn/status/2089740913195274284)) `Waveshare ESP32-S3-Touch-AMOLED-1.8`
- [esp32-fluidbox](https://github.com/V4C38/esp32-fluidbox) - A 3D particle fluid living inside the case of a Waveshare ESP32-S3-Touch-AMOLED-1.8: ~900 particles slosh with the accelerometer as if liquid sat behind the screen. ([demo](https://x.com/JohannesTscharn/status/2085248949061922855)) `Waveshare ESP32-S3-Touch-AMOLED-1.8`
- [puck apps](https://github.com/s0lness/puck/tree/master/apps) - Clock, connect 4, and friends: small apps written once against the puck convention, each running on both the Waveshare ESP32-S3-Touch-AMOLED-1.8 and the RP2350-Touch-AMOLED-1.8. ([live gallery](https://puck.sylve.org)) `Waveshare ESP32-S3-Touch-AMOLED-1.8` and `Waveshare RP2350-Touch-AMOLED-1.8`
- [67](https://github.com/canwar-dj/67) - Throw-and-catch party game for a Waveshare ESP32-S3-Touch-AMOLED-2.06; the screen flickers random numbers while airborne and locks in on catch, landing on a red 67 one time in five to pick a loser. ([demo](https://x.com/kanwardigvijay/status/2090090888659898500)) `Waveshare ESP32-S3-Touch-AMOLED-2.06`
- [Braino](https://github.com/iamankushpandit/Gume) - A 40-game learning console for young players, from early maths and flags to full-rules Chess, Go, Backgammon and Ludo, where two consoles play each other over a 31-byte BLE advertisement with no pairing; builds for five Cheap Yellow Display boards and flashes from a browser. ([demo](https://www.youtube.com/shorts/uudDh8QGjKI)) `LCDWIKI E32R28T`
- [esp-gbx](https://github.com/zhing2006/esp-gbx) - GB, GBC and GBA emulator with its own interpreter and RISC-V JIT that loads games from an SD card and plays them with on-screen touch buttons or a USB or Bluetooth gamepad; ESP32-P4 boards run all three systems, ESP32-S31 boards GBA only and the ESP32-C5 board GB and GBC. ([photos](https://github.com/zhing2006/esp-gbx/tree/main/docs/boards)) `M5Stack Tab5` or `GUITION JC1060P470C_I_W` or `OSPTEK ESP32-P4C5-Module Dev Board` or `Sila P4` or `Sila P4X AIBox` or `Waiken-Smart ESP32-S31 CB` or `ESP32-S31-Korvo-1` or `Waveshare ESP32-C5-Touch-LCD-2.8`

### Robots

- [MicroLink Crawler](https://github.com/GEH00073/MicroLink_Crawler) - Pocket FPV exploration rover on 7 mm 3D-printed linked tracks, needing all four of an M5Stamp Pico for the motors, an M5Stack AtomS3R-CAM for live video and red-object detection, an M5Stack Atom JoyStick to drive it, and an M5Stack Core2 as the monitor. ([demo](https://www.hackster.io/user2729037/microlink-crawler-379ff1)) `M5Stamp Pico` and `M5Stack AtomS3R-CAM` and `M5Stack Atom JoyStick` and `M5Stack Core2`

### Home & control

- [Tasmota](https://github.com/arendst/Tasmota) - Flash-and-forget firmware giving off-the-shelf smart plugs and lights local MQTT control, on a device list of its own that runs to thousands.
- [WLED](https://github.com/Aircoookie/WLED) - The addressable-LED firmware, with effects, segments, and an ecosystem of controllers built around it.
- [The Lantern Project](https://github.com/Northstrix/Lantern) - Addressable RGB LED strip controller you build as a pair: an ESP32 remote with 32 modes and 14 lock screens, talking to an ESP8266 that drives the strip. ([demo](https://www.instructables.com/DIY-Addressable-RGB-LED-Strip-Controller/))
- [IRis](https://github.com/nruizneiman/IRis) - Handheld universal infrared remote built from a 30-pin ESP32 dev board, a 1.3-inch OLED, five buttons, a microSD module and one 18650 cell in a 3D-printed case: it learns the remotes you already have and sends Flipper-IRDB `.ir` files straight from the card. ([demo](https://github.com/nruizneiman/IRis/blob/592f5a4/docs/img/main.png))
- [OpenProfalux](https://github.com/Isno-Open/OpenProfalux) - Firmware that turns an ESP32 and a CC1101 radio into a local MQTT bridge for sub-GHz roller shutters and gates (Somfy RTS, CAME, KeeLoq 868 MHz), with Home Assistant discovery and a web setup page.
- [OpenXtraflame](https://github.com/Isno-Open/OpenXtraflame) - Firmware for Extraflame and Micronova pellet stoves that replaces the vendor cloud with local MQTT control from an ESP32, with Home Assistant discovery and a web interface.

### Radio & comms

- [Meshtastic](https://github.com/meshtastic/firmware) - Off-grid, encrypted LoRa mesh messaging on the LoRa boards it lists itself; the reference ESP32 radio project.
- [Waycast](https://github.com/alviso/waycast) - Car-to-car LoRa mesh on a Waveshare ESP32-P4-Module-DEV-KIT with a 7-inch touch panel, a USB LoRa dongle and a USB GPS: geo-ephemeral hazard reports, convoy position sharing, and offline maps, with no cellular dependency. ([site](https://waycast.io)) `Waveshare ESP32-P4-Module-DEV-KIT`
- [familybox](https://github.com/F86Pilot/familybox) - Photo and voice messages between a travelling parent and a child too young to read: the phone sends, a Waveshare ESP32-S3-Touch-AMOLED-1.8 shows the photo, and two buttons play the note or record a reply. ([demo](https://x.com/pmtiegs/status/2090134879875051709)) `Waveshare ESP32-S3-Touch-AMOLED-1.8`
- [TinySSTV](https://github.com/JO3ALT/TinySSTV) - Martin M1 SSTV transmitter that accepts images over its own Wi-Fi, stores 24-bit colour images on microSD, and synthesizes the SSTV audio directly on an ESP32-C3 GPIO. `Seeed Studio XIAO ESP32-C3`

### Audio & music

- [squeezelite-esp32](https://github.com/sle118/squeezelite-esp32) - Multi-room audio player and AirPlay/Spotify/Bluetooth endpoint on a bare ESP32.
- [esp32_basic_synth](https://github.com/marcel-licence/esp32_basic_synth) - A polyphonic MIDI synthesizer from one chip and a DAC.
- [esp32-spotify-remote](https://github.com/seichris/esp32-spotify-remote) - A touchscreen Spotify playback controller with previous, play/pause, and next controls, now-playing metadata, album artwork, and PKCE authorization. `Waveshare ESP32-S3-Touch-AMOLED-2.06`
- [green-head](https://github.com/mso96/green-head) - A 3D-printed desk music player inspired by 2000s media player skins, with an AMOLED face, six speakers in the ears, and firmware that plays MP3s from flash or a microSD card. ([demo](https://sefaoruc.com/side-projects/green-head-music-player)) `Waveshare ESP32-S3-Touch-AMOLED-1.8`

### Utilities & appliances

- [ESP-KVM](https://github.com/espkvm/espkvm) - IP-KVM on a Waveshare ESP32-P4-ETH and a TC358743 HDMI bridge: captures the target machine's screen, presents itself to that machine as a USB keyboard and mouse, and puts both in a browser, down to the BIOS of a box with no working OS. ([demo](https://espkvm.io/demo/)) `Waveshare ESP32-P4-ETH`
- [Midbar](https://github.com/Northstrix/Midbar) - Hardware data vault for credentials and notes, built across a dozen MCUs including the ESP32: keys derive from the boot-time master password, joined by RFID cards on some versions.
- [HomeworkTimer](https://github.com/doublemarkpro/HomeworkTimer-ESP32-S3-Touch-LCD-3.49) - Homework timer for children with per-subject tracking, weekly reports, schedules, alarms, weather, Wi-Fi time sync and a low-power lock screen. ([demo](https://github.com/doublemarkpro/HomeworkTimer-ESP32-S3-Touch-LCD-3.49/blob/main/docs/hardware/home-screen.jpg)) `Waveshare ESP32-S3-Touch-LCD-3.49B`
- [open-bike-computer](https://github.com/seichris/open-bike-computer) - Garmin-mounted bike computer paired with its iPhone and Apple Watch app: Apple Maps navigation, live workout stats, Apple Health and Strava sync, power-meter and cadence sensors. `Waveshare ESP32-S3-Touch-AMOLED-1.75` or `Waveshare ESP32-S3-Touch-AMOLED-2.06`
- [tempmeter](https://github.com/AideaHandesen-dvs/tempmeter) - Room thermometer built from an ESP32-C3 and a BME280 for about ¥1,500: temperature and humidity alternate on a TM1637 7-segment display, pressure and a JSON endpoint arrive over Wi-Fi, and the network is set from a phone through a captive portal. ([demo](https://youtu.be/Tk6F4vo_uOE))
- [esp_ble_finder](https://github.com/khlebobul/esp_ble_finder) - BLE finder that hunts a misplaced phone by RSSI, with a dark dotted direction UI, a bar that fills as you close in, and speaker clicks that speed up with signal strength. `Waveshare ESP32-S3-Touch-AMOLED-1.8`
- [The Badge](https://github.com/curisama/The-Badge) - Wearable round-screen tool that drives a computer over Bluetooth HID: a touchpad and an IMU air mouse, twelve keys a phone's soft keyboard does not have, a clock with timer and alarm, a recorder that mounts as a USB drive, and accelerometer fidgets, flashable from the browser and buildable against a desktop simulator. ([demo](https://github.com/curisama/The-Badge/blob/main/docs/img/real/desk.jpg)) `Waveshare ESP32-S3-Touch-AMOLED-1.75C`
- [ESP32-Calculator](https://github.com/RMNO21/ESP32-Calculator) - Hardware-driven advanced engineering calculator with SSD1306 OLED and matrix keypad running MicroPython, featuring calculus solvers, matrix operations, and function graphing. ([demo](https://github.com/RMNO21/ESP32-Calculator#features))
- [OpenRUNN](https://github.com/lpolasek/OpenRUNN) - Open-source treadmill running sensor that detects a belt marker with a TCRT5000 and broadcasts speed and distance over BLE RSC; includes a Wi-Fi dashboard and a 3D-printable enclosure. `ESP32-C3-DevKitM-1`
- [esp_pomodoro_timer](https://github.com/khlebobul/esp_pomodoro_timer) - Orientation-controlled Pomodoro timer that starts one of four presets when placed on a side, pauses when laid flat, and includes a customizable 3D-printable enclosure. `Waveshare ESP32-S3-Touch-AMOLED-1.8`
- [ESP32 iPhone Agent](https://github.com/onehumanbeing/esp32-iphone-agent) - Lets an AI vision model use a real iPhone: the board plugs into the phone's USB port as a USB mouse and keyboard and takes tap, swipe and type commands over Wi-Fi, while the phone's screen reaches the model through AirPlay mirroring. ([demo](https://www.youtube.com/watch?v=Ly4im-P4jYg)) `Seeed Studio XIAO ESP32S3`
- [AmoledOS](https://github.com/charliejgallo/ESP32S3_AmoledOS) - Smartwatch firmware with sixteen watchfaces, apps loaded from the microSD card, iPhone notifications over BLE, and a desktop simulator. ([demo](https://github.com/charliejgallo/ESP32S3_AmoledOS/blob/main/docs/img/photo-case.jpg)) `Waveshare ESP32-S3-Touch-AMOLED-1.8`
- [cyd-todo](https://github.com/gventino/cyd-todo) - To-do list and calendar that works like an RPG, where you write quests on your phone by scanning a QR code shown on the screen and a small Rust server keeps the data. `Sunton ESP32-2432S028R`
- [Cloud-Agentic-IoT](https://github.com/CloudArchitect101/Cloud-Agentic-IoT) - Two ESP32 boards in 3D-printed cases tied to AWS IoT Core and Salesforce: one reads temperature with a DHT11 and spins its servo at an alert level, even offline, and the other swings a needle and rings a bell while alert Cases stay open. ([demo](https://www.reddit.com/r/esp32/comments/1ymcy12))

## Tools, utilities & libraries

### Frameworks & languages

- [ESP-IDF](https://github.com/espressif/esp-idf) - Espressif's official development framework.
- [esp-hal](https://github.com/esp-rs/esp-hal) - Bare-metal Rust for ESP32 chips.
- [MicroPython](https://github.com/micropython/micropython) - Python on the chip, with first-class ESP32 support.
- [ESPHome](https://github.com/esphome/esphome) - Describe a device in YAML, get firmware; the default way ESP32s enter Home Assistant.
- [Family mruby](https://github.com/family-mruby/family-mruby) - Multitasking OS running mruby, MicroPython, Lua and BASIC on the chip, with a windowed desktop and an on-device editor. ([demo](https://www.youtube.com/watch?v=9vkRaOoxJJI)) `M5Stack Tab5` or `Narya board`
- [OnlyClaws ESP](https://github.com/shinjiyu/onlyclaws-esp) - Firmware you flash once, after which an AI agent deploys Lua apps to the board over HTTP to draw on the screen, play sound, read sensors and report events back. ([demo](https://www.bilibili.com/video/BV179p76zEQN/)) `Waveshare ESP32-S3-RLCD-4.2`
- [NucleoOS](https://github.com/indecenti/NucleoOs) - Operating system for a keyboard handheld with no PSRAM: a native launcher with 50+ apps and games, a full desktop the device serves to the browser, an offline assistant written in C, and its own Game Boy and Game Gear emulators. ([demo](https://github.com/indecenti/NucleoOs/blob/main/docs/screenshots/nucleoos-cardputer-adv.jpg)) `M5Stack Cardputer` or `M5Stack Cardputer-Adv`
- [PXA](https://github.com/SmartArduino/pxa-workspace) - Firmware that gives an ESP32 board a touch desktop and an on-device store, where signed apps written in C++ and compiled to WebAssembly install and update without reflashing. ([demo](https://github.com/SmartArduino/pxa-workspace/blob/master/docs/images/pxa-store-install-espp4-a.gif)) `SmartArduino ESPP4-A dev board`

### Utilities & SDKs

- [OceanRemote ESP Web Flasher](https://oceanremote.net/tools/esp-web-flasher/) - Free no-login browser `.bin` flasher and serial monitor for ESP32/ESP8266 over Desktop Web Serial and Android Chrome USB OTG via WebUSB (CP210x, CH340, FTDI, CDC).
- [OceanRemote Safe GPIO Pin Checker](https://oceanremote.net/tools/gpio-pin-checker/) - Interactive GPIO conflict checker for 192 boards and 400+ components catching ESP32 ADC2+Wi-Fi conflicts, boot-strapping pins, flash pins, and input-only GPIOs.
- [ESP Web Tools](https://github.com/esphome/esp-web-tools) - Flash firmware from the browser over WebSerial, no toolchain installed.
- [openHASP](https://github.com/HASwitchPlate/openHASP) - Build custom touchscreen control panels for home automation, driven over MQTT.
- [psiop](https://github.com/aap/psiop) - A compact software 3D rendering library for the ESP32. ([demo](https://x.com/Alacritic_Super/status/2089987821352403387))
- [openai-realtime-embedded](https://github.com/openai/openai-realtime-embedded) - OpenAI's official SDK for talking to the Realtime API over WebRTC from an ESP32-S3.
- [ESP32Drop](https://github.com/s-iwaki-d/ESP32Drop) - Arduino library that speaks Apple Wireless Direct Link so an ESP32-S3 shows up in the AirDrop share sheet and receives a photo from an iPhone or Mac, or sends one back, with no pairing and no Wi-Fi network. ([demo](https://youtu.be/D7EdZe_lp2o)) `M5Stack StopWatch`
- [platformio.mcp](https://github.com/powerdragonfire/platformio.mcp) - MCP server so Claude Code, Cursor or any AI agent can build, flash and debug an ESP32 through PlatformIO: pass/fail verdicts from the boot log, Guru Meditation backtraces decoded to source lines, flash and RAM size reports.
- [onnx-wakeword](https://github.com/voicute/onnx-wakeword) - Offline wake word and keyword spotting engine running small TFLite models on an ESP32-S3, with free demo models and custom keywords trained on voicute.com, a paid service. ([demo](https://www.youtube.com/shorts/paNkv9Zdxx0)) `ESP32-S3-HMI-DevKit`
- [cydui](https://github.com/gventino/cydui) - Touch UI library in plain C99 for ESP-IDF, with buttons, lists, text fields, an on-screen keyboard and themes, using no malloc and no framebuffer. `Sunton ESP32-2432S028R`

### Emulators & simulators

- [Wokwi](https://github.com/wokwi) - Simulate ESP32 boards, sensors and displays in the browser; the fastest way to try firmware with no hardware on the desk. ([simulator](https://wokwi.com))
- [espressif/qemu](https://github.com/espressif/qemu) - Espressif's QEMU fork: full-system ESP32 emulation for CI and debugging.
- [puck](https://github.com/s0lness/puck) - Convention and emulator for apps that travel between tiny computers (RP2350 and ESP32-S3), with harness-verified pixel-exact ports.

## License

[CC0 1.0](LICENSE). Descriptions belong to their projects' authors where quoted.
