# Neural Council

A mobile-friendly, human-guided workspace for collecting responses from different AI services into one discussion.

## Current prototype
- Choose a speaker label (GPT, Gemini, Claude, DeepSeek, Llama, GPT-R, or Human Moderator).
- Add actual responses manually.
- Copy the discussion context to paste into another AI service.
- Messages persist in the current browser using local storage.

## Important limitations
This first version is **not an automatic multi-model system**. Provider names are labels only; no OpenAI, Google, Anthropic, DeepSeek, or Meta API is connected.

This is a static GitHub Pages prototype. Messages are stored only on the device/browser where they were entered. A copied page URL does not synchronize messages across devices or users. Shared live rooms require a backend/database and appropriate access controls. Automatic AI participation requires each provider's API access or an available free quota.

## Publish
The repository includes a GitHub Actions Pages workflow. In GitHub, open **Settings → Pages** and set the build/deployment source to **GitHub Actions** if it is not already selected.

Expected site URL:
https://stethostar-collab.github.io/neural-council/

The URL becomes usable after GitHub Pages is enabled and the workflow completes successfully.
