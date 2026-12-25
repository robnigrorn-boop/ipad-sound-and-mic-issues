# Key Quest

A single-page game that teaches kids to play the Casio CT-S400 keyboard: songs from beginner to Level 5, Sound Studio riffs, Casio and Beat Lab lessons, Beat Builder, badges and stickers.

## Run it

- **Computer:** open `index.html` in Chrome or Edge. A USB cable to the Casio gives the best note detection (Web MIDI).
- **iPad:** host it over https (for example by dragging a folder holding `index.html` onto Netlify Drop) and open the link in Safari. iPad browsers have no Web MIDI, so the game listens through the microphone, which needs https.

## iPad sound and mic notes

- Sound is unlocked on the first tap, and kept playing through the iPad's silent switch.
- While the mic is on, the page uses a "play and record" audio session; a playback-only session would block the mic.
- If the mic is still blocked: in Safari tap **aA** → Website Settings → Microphone → Allow, and check Settings → Safari → Microphone.
