# FitnessHunt Nova mockup

This is a clickable mockup of the FitnessHunt Nova member and staff app. It uses the Studio Bright Citron look, with Nova Deep Green available after sign-in. It is a demo, not the live product.

## Open it on a phone

The review build is on the `review/studio-first` branch. GitHub Pages still shows the older main version until that review is approved.

To try this build, clone or download the review branch, then serve the folder.

**iPhone**
1. Open the local or shared link in Safari.
2. Wait for the FitnessHunt Nova mark, then tap Member login.
3. Use mobile number `9845011220` and code `123456`.

**Android**
1. Open the local or shared link in Chrome.
2. Wait for the FitnessHunt Nova mark, then tap Member login.
3. Use mobile number `9845011220` and code `123456`.

A downloaded file is the backup. Keep the `fonts` and `assets` folders next to `index.html`.

On iPhone, a downloaded HTML file usually will not run as an app. Serve the folder and open the link in Safari.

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
