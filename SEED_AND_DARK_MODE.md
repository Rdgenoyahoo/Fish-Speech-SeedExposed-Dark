# Fish Speech: Seed Used + Dark Mode

This branch adds two practical WebUI improvements:

- Shows the exact seed used after every generation.
- A seed of 0 creates a random positive seed and displays it for reuse.
- Entering the displayed seed reproduces deterministic inference settings.
- Starts the Gradio WebUI in dark mode by default.
- The existing --theme argument still allows light mode.

No checkpoints, reference voices, generated audio, or virtual environments are included.

Upstream project: https://github.com/fishaudio/fish-speech
