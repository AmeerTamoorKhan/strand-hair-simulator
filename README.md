# Strand Hair Simulator

A real-time, strand-based human hair simulator that runs in the browser. It's a single HTML file with no dependencies (WebGL2).

**Live:** deployed on Cloudflare Workers (static assets) from this repo.

## Physics
- About 840 simulated guide strands (25 points each), solved at 120 steps per second with Dynamic Follow-The-Leader (Müller et al. 2012). Strands can't stretch, and damping is built in.
- Strands resist bending only near the root, and hair resting on the scalp grips the head through friction.
- Hair collides with a sculpted head and upper body. The shapes are stored as signed distance fields: precomputed 3D grids that give the distance to the surface from any point.
- Hair interacts with hair through a voxel grid that adds friction between strands and keeps the hair full.
- Gravity, air drag and gusty wind.
- An invisible rounded shield keeps the space in front of the face clear.

## Rendering
- Up to 80k drawn strands, each following its 3 nearest simulated strands on the same side of the part, drawn with instanced line strips.
- Clumped locks, S-waves, curls, frizz and flyaways.
- Hair shading based on Marschner's model (white shine, coloured shine, light through the hair), self-shadowing from the hair's density, and shadows from the head.
- The face is sculpted in code from signed distance fields, with almond-shaped eyelids, lips with a cupid's bow, the groove above the lip, and an oval jaw.
- Skin shading tints shadows red the way light scattering under skin does, adds lip gloss, and lets the face cast soft shadows on itself.
- Eyelashes (curled upper, fine lower) and eyebrows are real strands; the eyes have a detailed iris and wet highlights and follow the cursor (toggle: **Eyes follow**).

## Interaction
- With **Grab hair** on (off by default), drag the hair to grab a lock and pull it; it falls back naturally when released.
- Drag elsewhere to orbit, right/shift-drag to move the head, ctrl-drag to turn it, scroll to zoom.
- Head motions: shake, nod, hair flip, jump, idle sway.
- Controls for hair colour, length, waves, curl, frizz, clumping, strand count, stiffness, damping, friction, volume, gravity, wind, skin tone, eye colour and light angle.

## Run locally
Open `index.html` in any browser that supports WebGL2.

## Build and deploy
`index.html` is the readable source. `npm run build` writes the served site to `dist/` (script minified and obfuscated, CSS and markup compacted, icons copied).

Cloudflare Workers Builds deploys on every push to `main`:
- Build command: `npm run build`
- Deploy command: `npx wrangler deploy` (serves `dist/`, see `wrangler.jsonc`)

Manual deploy from a machine logged in to Wrangler: `npm install && npm run deploy`.
