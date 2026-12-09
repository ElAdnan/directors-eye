# Director's Eye

A web tool that tries to identify the director of a film from its still images alone, by reading their **colours, framing and light (lumière)**.

**Live page:** https://eladnan.github.io/directors-eye/

## How it works

1. **Upload 1 to 8 stills** from the same film.
2. **Visual fingerprint (in the browser).** The page measures each frame and the reel as a whole:
   - dominant colour palette
   - brightness, contrast and shadow area (low-key vs high-key lighting)
   - saturation and colour temperature (warm/cool)
   - left/right symmetry of the composition
   - aspect ratio (letterbox bars detected automatically)
3. **Verdict.**
   - **AI mode:** with an Anthropic API key, the frames and measurements are sent to Claude, which names the 3 most likely directors with a confidence score and reasons about colour, framing and light, and names the film if it recognises it.
   - **Offline mode:** without a key, the measurements are compared with built-in style profiles of 14 directors (Wes Anderson, Kubrick, Fincher, Wong Kar-wai, Villeneuve, Nolan, Tarantino, Refn, Sofia Coppola, Bergman, Lynch, Malick, Spielberg, Tarkovsky).

Everything is a single `index.html` file with no build step. The API key is only kept in the open browser tab.

## Credits

- **Course:** Module Intelligences Artificielles
- **Professor:** Pr. Mahdi ZHAR
- **Students:** Adnane DOUIDI and Nahid HMIDI
