# Starlog

A small habit journal where every finished task becomes a star in your own night sky.
Stars of the same kind (body, mind, people) get joined into constellations in the order you add them.

Built with plain HTML, CSS and JavaScript. No frameworks, no build step.

## Features
- Canvas-drawn sky with twinkling stars and soft glow
- Hover a star to read what it was and when you added it, click to remove it
- Saves to `localStorage`, so your sky is still there when you come back
- Respects `prefers-reduced-motion`, handles high-DPI screens and window resizing

## Run it
Open `index.html` in a browser. To put it online, push the folder to GitHub and
turn on Pages under Settings -> Pages.

## What I'd add next
- Export the sky as a PNG
- A date filter to see a single month
- Keyboard access for stars

## Things I learned
- Scaling a canvas with `devicePixelRatio` so it stays sharp on retina screens
- Spreading random points out by sampling several candidates and keeping the one furthest from the rest
