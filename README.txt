SERVER ONBOARDING ACADEMY: COMPUTE ENGINEER BASIC TRAINING, OFFLINE
===================================================================

THE ACADEMY IS TWO PAGES: index.html (12 training levels, B0 to B11) and simulation.html (the final mission).
No other page, image or script is needed. It works offline and on GitHub Pages.

QUICK START
- Windows: double-click Start-Academy.bat. It opens index.html in a clean 1280x760 app window
  (sized for a 14-inch display), using Edge or Chrome, with the default browser as a fallback.
- Mac / Linux / manual: open index.html in Microsoft Edge, Google Chrome or any modern browser.
- GitHub Pages: upload index.html and simulation.html (and, if you like, Start-Academy.bat and README.txt) to the repository root.
  Switch on Settings > Pages for the repository. The Academy opens at https://<user>.github.io/<repo>/
  because GitHub serves index.html automatically.

FILES (KEEP THESE EXACT NAMES)
1. index.html          The training: levels B0 to B11, then the final-mission hype page.
2. simulation.html     The final mission: the Rack and Stack simulator, and the certificate.
3. Start-Academy.bat   Optional Windows launcher. Keep it in the same folder as index.html.
4. README.txt          This guide.
Keep index.html and simulation.html in the same folder with these exact names.

FILES YOU CAN DELETE FROM THE OLD ACADEMY
basics.html, basics-site.html, basics-compute.html, basics-network.html, basics-storage.html and
Training.html are no longer used. There is no role selection. (Replace your old simulation.html
with the new one: it now links back to index.html and awards the certificate.)

HOW EACH LEVEL WORKS (THE SAME SIX STEPS EVERYWHERE)
1. Briefing        A high-criticality incident, then "What your task is" with the locked task list.
2. Learn           Short lessons with plain explanations, a real-life comparison, a "Words used here" box
                   and simple 2D diagrams where hardware is discussed. Abbreviations are expanded at first use.
3. Knowledge check Questions on what you just learned. Every answer is explained, right or wrong.
                   A perfect score shows a confirmation. A low score (60% or less first try) shows an optional
                   review card with links to the lessons you missed. It never blocks you from continuing.
4. Incident tasks  A reminder of the incident, then 5 tasks. Wrong calls lower the service-health meter.
                   All tasks right first time shows a congratulations: zero business outage.
5. Debrief         What you did, and the rule behind each action.
6. Scorecard       First-try accuracy for the Knowledge check and Incident tasks, points, stars,
                   and a "Review these" list that jumps back to the lessons you missed.

LEVELS
B0 IT foundations | B1 Server hardware and safe servicing | B2 Physical install |
B3 Remote management and BMC security | B4 POST, firmware and health baseline | B5 Storage and RAID |
B6 Building a server | B7 Patching and updates | B8 Directory and access |
B9 Security hygiene and vulnerabilities | B10 Backup and recovery | B11 Capstone: onboard a server

NAVIGATION, SAVING AND RESETTING
- Levels unlock in order. Only B0 is open at the start; each next level opens when the previous one
  is finished (reaching its scorecard).
- Back (the arrow in the header) goes back one step inside a level and keeps the answers you gave.
  The house icon returns to the level list. The step dots at the top jump to any step you have reached.
- Progress saves automatically after every step. The level list shows Resume for an unfinished level.
- The circular arrow in the header starts the current level over (its score is cleared).
  "Reset all progress" on the level list clears every level and locks levels B1 to B11 again.

THE FINAL MISSION AND THE CERTIFICATE
- When the learner finishes B11, the scorecard button becomes "Go to the final mission". It opens a
  hype page that explains what the simulation involves and has a "Start the simulation" link.
  The home list also shows a "Final mission unlocked" card once all 12 levels are done.
- simulation.html only opens after all 12 levels are finished (or from the Start the simulation link).
- When the simulator install is finished, the handover score is shown and a certificate opens:
  "Compute Engineer's Basic Training". The learner types their name, sees the certificate live,
  and downloads it as a PNG picture (or prints it). Completing the simulation earns the certificate;
  the handover score is printed on it.
- The home list keeps a "view or download" link to the certificate. "Reset all progress" removes it.

SAFETY NOTE
Physical work is never an answer option in this training. Physical tasks are always done by the site team
following the vendor documentation and the approved site process.

IMPORTANT NOTES
- Offline storage: progress is saved in your browser's localStorage. Use the same browser on the same
  computer to keep your progress. Clearing browser data clears the progress and locks the levels again.
- Progress on a GitHub Pages address is separate from progress opened from a local file.
- Review notice: the content reflects general enterprise and plant good practice. Have your vendor engineers
  and your local site standards and security owners review it before it is used for live-site sign-off.
