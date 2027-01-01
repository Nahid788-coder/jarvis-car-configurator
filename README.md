# JARVIS Car Configurator

3D JARVIS-style car configurator and design studio. Design your own BMW concept, inspect every part, explore a 90-car global catalog, save builds in the browser and share a spec sheet.

Live: https://jarvis-car-configurator.vercel.app/
Also: https://nahid788-coder.github.io/jarvis-car-configurator/

## Run on your laptop

```bash
git clone https://github.com/Nahid788-coder/jarvis-car-configurator.git
cd jarvis-car-configurator
git checkout laptop-work
```

Then either open `index.html` directly in your browser, or serve it:

```bash
npx serve .
# or
python3 -m http.server 5173
```

Open http://localhost:5173 (or the port shown). No build step and no install needed — the whole app is in `index.html`.

## Notes

- Saved builds stay in your browser (local storage), they are not in a database in this static version.
- The database-backed version lives in Muse as "JARVIS Car Studio Full Stack".
- Edit `index.html`, commit and push; Vercel/GitHub Pages redeploy from `main`, so merge `laptop-work` into `main` when your changes are ready to go live.
