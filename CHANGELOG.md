# Changelog

## 0.1.2 - 2026-12-01

- Discover Croli 0.0.19's free-device proxy from running Croli agent processes on macOS (`ps eww -ax`) and Linux (`/proc/<pid>/environ`).
- Support any loopback port, and normalize Anthropic's `/r/<route>` base URL to the OpenAI-compatible `/r/<route>/v1`.
- Keep only loopback candidates; tokens never leave the local machine.

## 0.1.1 - 2026-11-29

- Put GPT-6.1 Sol, Claude Opus 5.5, GPT-5.6 Sol, and Claude Sonnet 5.5 ahead of DeepSeek in the model picker.
- Surface Croli's strongest international models in the Magpie discovery card and README.

## 0.1.0 - 2026-11-29

- Initial Croli local OpenAI-compatible provider.
- Automatic discovery of local routes and credentials.
- Manual local connection import.
- Dynamic model discovery and local-only URL validation.
