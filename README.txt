UbeGuide - Android source project with AI plant scan connected.

AI diagnosis endpoint:
https://ubeguide-ai-backend.onrender.com/diagnose

Build without installing Android Studio (using GitHub Actions):
1. Create a GitHub repository and upload/extract all files from this ZIP into the repository.
2. Make sure the .github/workflows/android.yml file is included.
3. Open the repository on GitHub, choose Actions, and run "Build UbeGuide APK" (or push to main).
4. When the workflow succeeds, open its run, scroll to Artifacts, and download UbeGuide-debug-apk.
5. Extract the artifact ZIP; install app-debug.apk on your Android phone.

The project has not been compiled or tested in this environment. The GitHub Actions build will reveal any build errors.
Keep your OpenAI API key only in the Render environment variables, never in the Android app.
