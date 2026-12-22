# Pelagic

[Open Pelagic](https://yonidavidson.github.io/pelagic/) to hear dolphin and whale sounds and try a turn of your own. **Experimental sounds. No verified translation.** Listen quietly on headphones, away from wildlife. Never broadcast to animals.

## Try an exchange

1. Choose a species and play an example.
2. Make a variation or record your own sound. Select **Play both** to compare.
3. Continue with the second sound or **Save exchange** in this browser’s notebook. Export a copy before clearing browser data.

## Share a dolphin note

Add `?text=` to prefill a plain-text note. This example opens with **Hello from the sea 🐬**.

<https://yonidavidson.github.io/pelagic/?text=Hello%20from%20the%20sea%20%F0%9F%90%AC>

Anyone with the link can read the note. It may appear in browser history and server logs. The note is **not a verified translation** and does not determine the sound. Opening the link does not autoplay audio.

In dolphin mode, open **Share a dolphin note** and choose **Copy link for X / Twitter**. This copies a URL without posting. Audio and notebook observations stay out of the link.

## What you hear on the public site

- **Bottlenose dolphin** — Synthetic whistles follow measured pitch at quarter speed. The model tries a new ending. Holding pitch steady performed better in testing.
- **Sperm whale** — Synthetic clicks use measured rhythms. The model samples a rhythm and pause from recorded timing patterns.
- **Humpback whale** — Glacier Bay recordings from the US National Park Service. Hand-set pitch changes preserve clip duration. No humpback model was trained.

Rust runs the sound models locally through WebAssembly. See [methods and limitations](https://yonidavidson.github.io/pelagic/#research) and [audio credits and reuse terms](https://yonidavidson.github.io/pelagic/#credits). Keep the credits with any audio you share.
