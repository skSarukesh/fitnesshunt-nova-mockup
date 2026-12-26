# FitnessHunt Nova mockup

This is a clickable mockup of the FitnessHunt Nova member and staff app. It is a demo, not the live product.

## Open it on a phone

The easiest way is the web link. Send friends the GitHub Pages link from this repo.

**iPhone**
1. Open the link in Safari.
2. Tap Continue as member.
3. Use mobile number `9845011220` and code `123456`.

**Android**
1. Open the link in Chrome.
2. Tap Continue as member.
3. Use mobile number `9845011220` and code `123456`.

A downloaded HTML file is less reliable. iPhone Files usually will not run this mockup as an app. Android can open `index.html` in Chrome if the `fonts` folder stays next to it. Prefer the link.

## Demo login

- Member number: `9845011220`
- Code: `123456`
- Any other number shows: No membership found, please contact your business.

Staff sign in opens Trainer, Manager, and Branch Admin. In the real app, the login decides the role.

## What you can try

- Check in, including camera off, a bad code, and a second check-in
- Open the assigned workout, diet, and history
- Book or cancel a class
- Trainer marks a PT session done, then the member approves or denies it
- Manager resolves a denial with a reason
- Branch Admin can view, and cannot edit

Sign out keeps the demo visit so staff can continue it. Reset demo starts over.

## Run it on this computer

Open `index.html` in a browser, or from this folder run:

```bash
python -m http.server 8766
```

Then visit `http://127.0.0.1:8766/`.
