# Двое говорят

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Two AI characters talk to each other on any topic you give them. You pick the topic, the names and the personalities; they take turns, argue, ask each other questions and play it out.

Live app: https://devonakill.github.io/ai-talk/

## How it works

1. The user signs in with Pollinations using the `<polli-connect>` button, so requests are paid from their own Pollen balance, with a spending limit they approve.
2. The app asks the model for a reply as each character in turn, passing the conversation so far.
3. Replies appear in two columns; the transcript can be copied with one click.

## Sign-in

The app never asks for a pasted API key. It uses the drop-in Pollinations connect element:

```html
<script defer src="https://cdn.jsdelivr.net/npm/@pollinations/ui@0.1.0-alpha.20/dist/connect.js"></script>
<polli-connect budget="2" expiry="7" models="text" permissions="usage"></polli-connect>
```

The user's scoped key stays in `sessionStorage` and is only used to call `gen.pollinations.ai`.

## Models

Requests go to `https://gen.pollinations.ai/v1/chat/completions` (OpenAI-compatible).
The model is chosen in the interface; the default is `openai/gpt-5.4-nano`.

## Running locally

Open `index.html` in a browser — no build step, no server, no dependencies.

## Privacy

No analytics, no third-party scripts apart from the Pollinations connect button. Nothing is stored on a server; the conversation lives in the tab.

## License

MIT
