# 404-synth
A 404 page that doubles as an interactive modular synth rack

## Structure

Everything is in `404.html`. There is no build step. In order, it holds:

1. Favicon, embedded fonts and styles
2. Page markup, including the logo
3. The sound engine
4. The interface: rack, patch cables, keyboard, step sequencer and controls

## Dependencies

Nothing to install and no network requests. It needs a browser with Web Audio.

Embedded in the file:

- [Modular Synth JS](https://github.com/craigdanj/Modular-Synth-JS) 1.0.1 (MIT), unmodified, from commit `5af5e4c`. The step sequencer calls its private `_pitch` and `_gate` methods, so check those when updating it.
- Space Grotesk, IBM Plex Sans and Atkinson Hyperlegible Mono (SIL Open Font License), trimmed to Latin characters
- The DWINZ logo and favicon

## Running it

Open `404.html` in a browser. To serve it with nginx, put it in the web root and add `error_page 404 /404.html;`.
