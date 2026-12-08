HOW TO GET THE APK (about 10 minutes, easiest on a computer)

1. Create a free account at github.com and sign in.
2. Click "+" > "New repository". Name it daily-checkin. Choose Private. Click "Create repository".
3. Click "uploading an existing file". Unzip this folder first, then drag in:
   package.json, capacitor.config.json and the "www" folder (with index.html inside).
   Click "Commit changes".
4. The build needs one more file in a hidden folder. Click "Add file" > "Create new file".
   In the name box type exactly:  .github/workflows/build.yml
   Open build.yml from this zip in a text editor, copy everything, paste it into the big box,
   then click "Commit changes".
5. Click the "Actions" tab. Wait for the run "Build APK" to show a green tick (about 5 minutes).
6. Open that run, scroll to "Artifacts", download "daily-checkin-apk" (a zip), unzip it.
7. Send app-debug.apk to your phone, open it, and allow "install unknown apps" when asked.

Notes:
- Entries are stored only inside the app on your phone. Uninstalling the app erases them.
- Use Visit > Show backup now and then, and keep that text somewhere safe.
- The PDF export does not work inside the app. Use "Copy summary" and paste it into a message or note.
