# FitnessHunt Nova mockup

This is a clickable mockup of the FitnessHunt Nova member and staff app. It uses the Studio Bright Citron look, with Nova Deep Green available after sign-in. It is a demo, not the live product.

## Open it

Send friends this link: https://sksarukesh.github.io/fitnesshunt-nova-mockup/

The files are also on GitHub: https://github.com/skSarukesh/fitnesshunt-nova-mockup

**iPhone**
1. Open the link in Safari.
2. Wait for the FitnessHunt Nova mark, then tap Member login.
3. Use mobile number `9845011220` and code `123456`.

**Laptop**
1. Open the same link in Chrome, Edge, or Safari.
2. Use the same demo login.

**Android**
1. Open the link in Chrome.
2. Tap Download Android app.
3. Open the downloaded APK and allow install from this source if Android asks.
4. Open FitnessHunt Nova and use the same demo login.

The Android app is a demo wrapper around this mockup. It is not the Play Store product.

## Demo login

- Member number: `9845011220`
- Code: `123456`
- Any other number shows: No membership found, please contact your business.
- Iron District is active. Lake Club is expired, so check-in there is closed.

Staff entry opens Trainer, Manager, and Branch Admin. In the real app, the login decides the role.

## What you can try

- Check in, including camera off, a bad code, another branch, a second check-in, and an expired membership
- Open membership, attendance, assigned workout, diet, classes, PT, progress, payments, and notifications
- Book, waitlist, or cancel a class
- Switch Studio Bright Citron and Nova Deep Green after sign-in
- Trainer creates and assigns a workout or diet, marks a PT session done, and sends a reminder
- Member approves or denies the PT session. Denial needs a reason
- Manager records agreement and resolves a denial with a reason
- Branch Admin can view, switch branch, and cannot edit

Sign out keeps the demo visit so staff can continue it. Reset demo starts over.

## Run it on this computer

From this folder run:

```bash
python -m http.server 8766
```

Then visit `http://127.0.0.1:8766/`.
