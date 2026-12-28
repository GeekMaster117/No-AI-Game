# No AI Game

A browser game I'm building without any AI-written code. There is no game engine underneath either: the physics, rendering and build pipeline are my own, in plain JavaScript.

**Status:** early. It is a physics sandbox for now, not a full game yet.

## What works today

- Spawn boxes with random sizes, colours and speeds, and watch them bounce off the edges
- Switch between two canvases, each with its own entities
- Physics that runs on its own 60-per-second timer, separate from drawing
- Entities with health, attack and defence, ready for gameplay

**In progress:** collisions between entities, using a quadtree so that only nearby ones are compared.

## Strict in development, small in production

JavaScript won't stop you from passing a string where a number belongs. So every class checks its inputs: types, ranges, references, and even who is allowed to move an entity or draw on a canvas. A mistake throws an error straight away instead of turning into a strange bug later.

Those checks would slow down a real game, so the build removes them:

1. **Transform:** a Babel step finds the check calls in the code and deletes them.
2. **Bundle:** esbuild joins everything into one file.
3. **Optimise:** Terser shrinks what is left.

About 26 KB of source becomes a 4.5 KB game.

## Run it

You need Node.js. To build and play the production version:

```sh
npm ci
node ci.js
npx serve dist
```

For development, serve `src` instead with `npx serve src`. No build is needed, and all the checks stay on.

## Where things are

| Path | What |
|---|---|
| `src/game.js` | Entry point |
| `src/entity.js` | Entities and their stats |
| `src/physics/` | Movement and collisions |
| `src/render/` | Canvas and drawing |
| `src/validations/` | The development-only checks |
| `ci/`, `ci.js` | Build pipeline |
