# Quishing Demo — QR Phishing Simulation

A self-contained, single-file HTML demo built for a cybersecurity class presentation on
**quishing (QR code phishing)**. It shows how a QR code can lead to a fake login page,
and then reveals — on screen, in your own browser — exactly what an attacker would have
captured. **No data is ever sent over the network.** Everything happens client-side.

## What it demonstrates

Two lures, picked from the home screen:

1. **Fake bank login** — a convincing fictional "SecureBank" page. After submitting fake
   credentials, an "attacker's view" panel shows what would have been stolen: username,
   password, OTP, and basic device fingerprinting info (browser, OS, screen size,
   timezone, language) — all reconstructed locally.
2. **Fake "Free WiFi" captive portal** — the most common real-world quishing lure: a
   poster or table tent at a café, airport, or train promising free WiFi if you scan a
   QR code. After "connecting" with a fake name/email/phone, the reveal screen explains
   why this works even without any hacking — the handed-over contact details are
   themselves the prize, and the portal still lets you online afterward so there's
   nothing to tip you off that anything happened.

Both flows are a QR code → a cloned-looking page → an on-screen reveal of exactly what
was captured and why the lure worked. There is no backend, no server, no API calls, and
no analytics — open `index.html` and everything runs in the browser.

## Run it locally

Just open the file directly:

```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Or serve it (recommended, since the QR code needs a real-looking URL to encode):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000 in your browser
```

Scanning the generated QR code with your phone will only work if your phone can reach
that URL — so for a live classroom demo, host it somewhere reachable (see below) or just
click the "open it on this device" link under the QR code instead of scanning.

## Host it for free (no login needed to view)

Any static-hosting option works since it's one HTML file with no build step:

- **GitHub Pages**: push this repo to GitHub, then enable Pages (Settings → Pages →
  Deploy from branch → `main` / root). Your demo will be live at
  `https://<your-username>.github.io/<repo-name>/`.
- **Netlify Drop / Vercel**: drag-and-drop the folder at app.netlify.com/drop for an
  instant public URL, no account required for Netlify Drop.

## Why it's safe to present

- No `fetch`, `XMLHttpRequest`, or form submission to any server — view-source and check
  for yourself.
- The "captured" data shown on the reveal screen is generated and displayed entirely in
  the visitor's own browser session.
- A persistent banner reminds viewers at all times that it's a simulation.

## License

Do whatever you want with this for educational use.
