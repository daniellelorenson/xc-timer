XC TIMER — PERSONAL IPHONE APP

WHAT THIS IS
A free, installable web app for personal cross-country meet timing. It stores your meets, permanent athlete roster, race groups, splits, and results in the browser storage on the device.

IMPORTANT IPHONE NOTE
The app calculates elapsed time from saved timestamps, not by relying on a stopwatch loop. If iOS suspends the app while you switch apps or lock the phone, the displayed race clock catches up when you return. You cannot tap athlete buttons while another app is covering XC Timer or while the phone is locked. Keep the phone awake during active finish-chute timing if possible.

HOW TO PUT IT ON YOUR IPHONE FOR FREE
The app needs to be served over HTTPS for offline installation/service-worker support. A free GitHub Pages site is one option:
1. On a computer, sign in to or create a free GitHub account.
2. Create a new public repository named xc-timer (or another name).
3. Upload index.html, manifest.webmanifest, and sw.js from this folder to the repository's main branch.
4. In the repository, open Settings > Pages. Under Build and deployment, choose Deploy from a branch, select main and /(root), then Save.
5. Wait for GitHub Pages to publish the site. Open the Pages URL on your iPhone in Safari.
6. Tap Share > Add to Home Screen > Add.
7. Open XC Timer from the new Home Screen icon. Open it once while online, then it can load offline after its files have been cached.

DATA / BACKUP
Data is stored locally in Safari's website data on the iPhone. Do not clear Safari website data or delete the app's website data if you want to preserve results. Export meet results to CSV regularly as a backup. This first version does not sync between devices.

HOW TO USE
1. Add a meet under Meets.
2. Create each race group and enter split markers separated by commas, ending with Finish.
3. Go to Athletes and build your permanent roster.
4. Return to Meets > Race groups > Select athletes for each group.
5. Open a race, tap START RACE, then tap each athlete at the next split marker. The last marker records their finish.
6. Use Undo last tap immediately if you tap the wrong athlete.
7. Results lets you review and export the selected meet.

NOTES
- For combined races, girls and boys appear in side-by-side columns.
- Finished runners move into separate Girls Finished and Boys Finished sections.
- For single-gender races, the unused column remains empty in this starter version.
- This is a starter version. Test it with a practice run before using it for official meet timing.
