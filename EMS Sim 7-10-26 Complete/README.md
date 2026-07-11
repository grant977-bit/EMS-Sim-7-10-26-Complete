# Southeast Texas Air Rescue — KGJT Dispatch Simulator

Personal fixed-wing EMS dispatch training simulator. Cirrus SR22 TN (N72ET), KGJT base.

## Deploy to Vercel (from scratch)

1. Push this folder to a GitHub repository
2. In Vercel: **Add New → Project** → import the repo
3. Framework preset: **Vite** (auto-detected)
4. Build command: `vite build` (default) · Output directory: `dist` (default) · Install command: `npm install`
5. Deploy. Done.

## iPad install

1. Open the production URL in **Safari**
2. Share → **Add to Home Screen**
3. Launch from the icon — full-screen PWA

## Live data sources (no API keys needed)

- METAR / TAF / PIREP / AIRMET / winds aloft: aviationweather.gov (FAA)
- Sun & twilight: api.sunrise-sunset.org
- Verify feeds anytime: **Settings → Data Link → Run Data Link Test**

Training tool only — not for operational use. Verify all data via ForeFlight/FSS.
