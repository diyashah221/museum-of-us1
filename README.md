# Museum of Us

A collection of our art, our things, and what we have learned.
Created by Diya Shah, Chinasa, Nike, Angel Rivera, and Brooke Schiano-Gonzalez.
Professor Shana L. Redmond · Teaching Assistant Ateeyah Abdul-Wasi

A walk-through 3D museum. Plain static files: no build step, no server code.

## Files

```
index.html            the museum (entry file — must be at the top of the repository)
data/exhibits.js      ALL text, captions, sources, music, and file names — edit this
assets/images/        artwork/, photovoice/, objects/, columbia-window.jpg
assets/videos/        objects/diya-object-video.mp4 (plays on the Objects wall)
css/style.css         colors and fonts of the cover and pop-up panels
js/                   museum code (world.js has the wall colors at the top)
vendor/three/         three.js 3D library (MIT license)
fonts/                EB Garamond + Inter (SIL Open Font License)
```

## Editing

- **Text:** open `data/exhibits.js` and change the words between the backticks. Empty fields are simply not shown.
- **Add a photo or artwork:** put the image in `assets/images/...`, then copy an exhibit block in `data/exhibits.js` and change its `image`.
- **Add a video to an object:** put an `.mp4` in `assets/videos/objects/` and add `video: "assets/videos/objects/NAME.mp4",` to that object. It plays on the wall beside its plinth.
- **Wall colors:** top of `js/world.js` (`WALL_COLORS`).
- Keep file names lowercase and paths without a leading `/`.

## Controls

Enter the Museum, then WASD or arrow keys to walk, mouse to look, Space or click to view the glowing exhibit, Esc to pause.
On the projected video: Space or click plays it, then turns the sound on and off.
