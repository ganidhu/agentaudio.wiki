# CLI and agent workflows

## Command reference

```bash
agentaudio doctor
agentaudio onboard
agentaudio list
agentaudio tone 440 --seconds 2 --device "AgentAudio 1"
agentaudio say "hello, this is a microphone test" --device "AgentAudio 1"
agentaudio play speech.wav --device "AgentAudio 1"
agentaudio record captured.wav --device "AgentAudio 2" --seconds 5
agentaudio analyze captured.wav
```

## Agent-facing audio tools

The CLI is deliberately scriptable so coding and testing agents can drive audio without a GUI:

```bash
# Native macOS TTS, temporary file handled automatically
agentaudio say "user says hello" --device "AgentAudio 1"
printf "long generated prompt" | agentaudio say - --device "AgentAudio 1"

# Prerecorded prompt or fixture audio
agentaudio play fixtures/user-question.wav --device "AgentAudio 1"

# Capture the app response when its output is AgentAudio 2
agentaudio record response.wav --device "AgentAudio 2" --seconds 8
agentaudio analyze response.wav
```

Pass `--rate` or set `AGENTAUDIO_SPEECH_RATE` to change native TTS speed, and pass `--voice` for a named macOS voice.

## Full-duplex testing

Use two devices as separate rigs: set the app input to `AgentAudio 1` and its output to `AgentAudio 2`. Playing into `AgentAudio 1` output injects microphone audio; recording `AgentAudio 2` input captures only the app response, without mixing the injected prompt into the capture.
