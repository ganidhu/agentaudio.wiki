# Installation

## Prebuilt release

Download the latest `agentaudio-macos-universal.zip` release asset, unzip it, then run:

```bash
./scripts/install-prebuilt.sh
```

The drivers are ad-hoc signed for local development use. Installation requires sudo and restarts `coreaudiod`.

## Build and install from source

```bash
make                  # builds two duplex loopback devices and the CLI
make DEVICES=3        # builds three independently named devices
make DEVICES=2 SAMPLE_RATE=16000 CHANNELS=1  # voice-agent-style mono devices
sudo make install     # restarts coreaudiod; use the same DEVICES value if customized
```

Then run:

```bash
agentaudio doctor
agentaudio onboard
```

The onboarding output shows the exact two-device microphone-injection/output-capture workflow for agents.

## Uninstall

```bash
sudo make uninstall
```
