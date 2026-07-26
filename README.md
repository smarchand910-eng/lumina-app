# Lumina

A single-file music visualizer. Laser beams, particles, spectrum and tunnel modes
that react to live audio, with optional Spotify now-playing and album-art theming.

**Live:** https://smarchand910-eng.github.io/lumina-app/

## Running it

Open `index.html` in a browser, or serve it over HTTPS. Everything is in the one
file — no build step, no dependencies.

## Audio sources

- **Microphone** — works everywhere, including phones. Play music out loud.
- **Tab / system audio** — desktop browsers only; not available on mobile.
- **Spotify** — connect with your own Client ID (PKCE, no secret needed). When
  Spotify is playing without a mic, the visuals are driven from the track tempo.

Spotify requires the page's exact URL to be registered as a redirect URI in your
app at developer.spotify.com. The connect dialog displays the exact string to
paste, derived from wherever the page is being served.

## Controls

- `M` or the dots — cycle visual modes
- `Space` — show/hide the UI
- Click anywhere — drop a light flash
