KETTLEBELL A/B — GUIDED PWA UPDATE

This is a single-screen guided workout app.
- Choose Workout A or B, then tap START WORKOUT.
- The five-minute warm-up starts immediately.
- Follow Next prompts through swings, ABC, accessories, balance and mobility.
- Timed sections count down; set-based exercises advance when you tap the action button.
- Audio starts at 100% app volume by default. Phone media volume still controls actual output.
- The screen wake lock is requested while a workout is running where supported.

To update your existing GitHub Pages site:
1. Open your kettlebell-ab repository in GitHub.
2. Go to Code, then Add file → Upload files.
3. Upload these files from this folder to the repository root, replacing existing files:
   index.html, manifest.webmanifest, sw.js, icon.svg, icon-192.png, icon-512.png
4. Commit the changes to main.
5. Wait for GitHub Pages to redeploy. On Android Chrome, close the installed PWA fully and reopen it. If it still shows the old version, clear the site's cached data in Chrome and reopen.

Important programming note:
- Workout B ABC is confirmed: each minute, complete 2 cleans + 1 press + 3 single-kettlebell front squats on one side, then repeat on the other side; alternate which side goes first each minute.
- Workout A's 20-minute double-kettlebell ABC remains set to the working alternating 1- and 2-complex cadence.
- Set-based work is advanced manually. The app does not guess your rep pace.


Warm-up update: the five-minute warm-up now guides the user through six individual timed movements: rotational arm swings (45s), side-to-side overhead reaches (45s), alternating lateral lunges (90s), front-to-back leg swings (30s each leg), and kettlebell halos (60s). Each movement has its own screen, countdown, instructions, and automatic transition.
