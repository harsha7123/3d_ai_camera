# Restaurant AI Camera: 3D install simulator

An interactive 3D model of a restaurant ("Harbor Grill") fitted with AI cameras. It shows:
- which cameras to buy and where each one goes;
- how the Cat6 / PoE wiring connects to the switch and the AI box;
- how video becomes an alert on a manager's phone;
- costed builds: budget, hybrid and all-smart-camera.

It is a single static page, `index.html`: three.js and fonts load from public CDNs, and there is no build step.

The system it simulates lives in [harsha7123/ai_camera](https://github.com/harsha7123/ai_camera).

## Run locally
Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deploy on Vercel
1. On vercel.com choose **Add New → Project** and import this repository.
2. **Framework preset:** Other. **Build command:** none. **Output directory:** `.` (the repository root).
3. Deploy. Every push to `main` redeploys automatically.

Or from a terminal:

```bash
npx vercel --prod
```

## Notes
- **Prices** are approximate US retail, checked in November 2026.
- **Not legal advice:** confirm camera-notice and employee-monitoring rules with counsel.
