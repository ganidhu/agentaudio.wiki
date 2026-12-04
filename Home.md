# AgentAudio overview

AgentAudio is a userspace CoreAudio HAL plug-in, not a kernel extension. Its first device is a 48 kHz stereo loopback: audio played into the virtual speaker appears on the virtual microphone. That means an agent can inject speech or generated tones into an app under test, and can record what the app sends to the virtual output.

## Driver provenance

The initial Swift AudioServerPlugIn structure is adapted from the MIT-licensed [Hush](https://github.com/timschmolka/hush) project. The loopback model follows the public behavior of BlackHole, while this implementation and control tooling are being built specifically for agent/app testing.
