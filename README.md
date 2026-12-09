### 100% vibe coded wrapper

# OpenJarvis UI

A desktop-style interface for [OpenJarvis](https://github.com/open-jarvis/OpenJarvis), featuring an animated interface, multiple visual themes, voice interaction, and a local Python bridge.

OpenJarvis UI is designed to provide a more interactive way to communicate with locally hosted AI models while retaining the ability to connect to compatible external AI providers.

## Features

- **Multiple interface themes** — Industrial, Arc Reactor, MAGI, HAL 9000, NERV Command, A.T. Field, and Psychographic-inspired interfaces.
- **Animated interface** — Reactive visual effects and animations that respond to assistant activity.
- **Chat interface** — Send messages and maintain conversation history.
- **Voice interaction** — Speech input and text-to-speech output.
- **Speech formatting** — Cleans up Markdown and other formatting before reading responses aloud.
- **Python bridge** — Connects the browser interface to the OpenJarvis backend.
- **Context management** — Limits oversized messages and conversation history to help prevent requests from exceeding model context limits.
- **Provider flexibility** — Designed to work with OpenJarvis and compatible AI API providers.

## Requirements

- Windows 10 or Windows 11
- WSL2 with Ubuntu installed
- Python 3.13
- Git
- An internet connection for initial setup and dependency installation
- An installed and configured OpenJarvis environment
- A compatible AI model

A dedicated NVIDIA GPU is not strictly required, but local model performance depends on your hardware.

## OpenJarvis Backend

The interface communicates with OpenJarvis through a local Python bridge.

OpenJarvis provides the model-serving and agent functionality, while the wrapper handles the user interface, communication, and presentation.

For an existing OpenJarvis installation, the server component can be installed with:

```bash
cd ~/.openjarvis/src
VIRTUAL_ENV="$HOME/.openjarvis/.venv" uv sync --extra server --active
```

The backend can then be started with:

```bash
jarvis serve
```

By default, the OpenJarvis server listens at:

```text
http://127.0.0.1:8000
```
