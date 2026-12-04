# AgentAudio overview

AgentAudio is a userspace CoreAudio HAL plug-in, not a kernel extension. Its first device is a 48 kHz stereo loopback: audio played into the virtual speaker appears on the virtual microphone. That means an agent can inject speech or generated tones into an app under test, and can record what the app sends to the virtual output.

## Status

macOS-VM-validated MVP. The driver builds as a universal ad-hoc-signed AudioServerPlugIn, multiple devices register as independent duplex virtual devices, and generated-tone loopback audio has been verified end-to-end: output written to one device is captured on that device's input while a second device remains silent.

## Current capabilities

- Configurable fleet count, sample rate, and channel count at build time
- Independent 32-bit float loopback rings per device
- Device listing with input/output stream counts
- Prerecorded audio playback through a selected virtual device
- Generated sine-wave tones and generated macOS speech
- WAV recording and simple peak/RMS analysis
- Clean install/uninstall through `make`

## Planned next

- A persistent configuration file instead of rebuild-time fleet settings
- Optional directional-only device exposure
- A small menu-bar/control app for non-terminal users
- Signed and notarized installer packages

## Driver provenance

The initial Swift AudioServerPlugIn structure is adapted from the MIT-licensed [Hush](https://github.com/timschmolka/hush) project. The loopback model follows the public behavior of BlackHole, while this implementation and control tooling are being built specifically for agent/app testing.
