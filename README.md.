# SmartBilling 
TurfBuddie: Tap-to-Play Intro

A single-page, 9-second animated intro concept for TurfBuddie, a turf and arena booking platform. One tap starts a short cinematic sequence with a soundtrack. It ends on a "Bowled." call-to-action with booking buttons.

Status: design concept / prototype. This is an independent redesign proposal and is not the production TurfBuddie website.

Preview

Open index.html in any modern browser (Chrome, Edge, Safari, Firefox), or enable GitHub Pages (see below) to get a shareable link.

<!-- Add a screenshot or GIF here once the repo is created: ![TurfBuddie intro](docs/preview.gif) -->
How it works
The page loads on the title screen: Find. Book. Play together.
The visitor taps anywhere. The animation plays automatically over 9 seconds and the audio starts at the same moment, at 80% volume.
The sequence ends on Bowled. with three actions: Book an arena, See tournaments and Replay.
The page then scrolls normally to the rest of the content.
Features
One-tap start (tap anywhere, or press Enter/Space on desktop)
Timed 9-second animation (not scroll-driven)
Background audio embedded in the file, played at 80% volume and faded out at the end
In-page Book an arena popup: sport, date, time slot, name, phone, with validation and a confirmation message. It makes no network calls and does not leave the page.
Replay button
Responsive layout for desktop and mobile
Light and dark mode aware
Respects prefers-reduced-motion (skips straight to the end screen)
Accessible dialog: focus handling, Esc to close, ARIA labels
Tech

Plain HTML, CSS and vanilla JavaScript in one self-contained file. There is no build step, framework or dependency. Fonts (Barlow Condensed and Manrope) load from Google Fonts, with fallbacks.

Project structure
.
├── index.html   # the whole project: markup, styles, script, embedded audio
└── README.md
Run locally
bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
# just open index.html in a browser, or serve it:
npx serve .
Publish with GitHub Pages
Push the repo to GitHub with the file named index.html.
Go to Settings → Pages.
Under Build and deployment, choose Deploy from a branch, select main and / (root), then save.
Your demo will be live at https://<your-username>.github.io/<repo-name>/.
Customising

All of this is in the <script> block of index.html:

What	Where
Animation length	const DUR=9000 (milliseconds)
Audio volume	audio.volume=.8 (0 to 1)
Audio file	the <audio id="bgm" src="data:audio/mpeg;base64,..."> tag
Button labels	the data-book buttons and the #bkT heading
Booking submit behaviour	the f.addEventListener('submit', ...) handler

To swap the audio, trim it to the animation length (for example with ffmpeg -t 9 -af "afade=t=out:st=7.6:d=1.4" in.mp3 out.mp3), base64-encode it, and replace the src value. Or point src at a normal file such as assets/intro.mp3.

Known limitations
Booking is a front-end demo only. Nothing is sent, stored or charged. To go live, connect the popup's submit handler to a real booking API.
Audio volume on iPhone/iPad: iOS Safari ignores volume set from JavaScript, so playback uses the device volume.
Autoplay rules: browsers only allow audio after a user gesture, which is why the intro starts on tap.
Integrating into the live TurfBuddie site

The production site is built with Next.js. To integrate:

Move the markup into a client component ('use client') such as components/ScrollIntro.tsx, with the CSS in a CSS module.
Replace document.querySelector calls with useRef, and run the animation loop inside useEffect with cleanup.
Load the fonts with next/font/google and put the audio in /public.
Render it above the existing hero in app/page.tsx (or pages/index.tsx), use the site's existing header, and keep a single <h1> on the page.
Point the Book an arena actions at the existing booking or login flow.
Credits and licensing
Design and development: your name here
Soundtrack: add the track name and artist, and confirm you have the rights to use it before publishing
TurfBuddie name and branding belong to their respective owner. Add a licence for your own code (for example MIT) if you want others to reuse it.
