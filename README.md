# Pour counter

Two standalone web pages that estimate how many millilitres have been poured. No build step and no server.

- `index.html`: camera version. Follows the liquid level in a glass from a live camera, a filmed clip or a photo.
- `timer.html`: timer version. Multiplies a calibrated flow rate by pouring time.

## Running it

Live camera needs HTTPS or localhost. To run it locally:

    python3 -m http.server 8000

Then open http://localhost:8000. Pictures and clips are processed in the browser and are not uploaded.

## Limits

Results are estimates. The camera version assumes a round glass with straight sides and can miss clear liquids. It has been tested on a computer-generated clip, not on real glasses.
