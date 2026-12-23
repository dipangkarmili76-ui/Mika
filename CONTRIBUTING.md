# Contributing to DIPANGKAR

Thank you for helping improve DIPANGKAR.

## Before making changes
1. Check existing issues and pull requests to avoid duplicate work.
2. For substantial changes, open an issue first to discuss the scope.
3. Work on a feature branch. Do not push experimental changes directly to the default branch.
4. Keep changes focused and preserve upstream Mika attribution and license notices.

## Development checks
Use a compatible Android development environment with the Android SDK installed.

For the app unit tests and debug APK build:

```bash
./gradlew :app:testDebugUnitTest :app:assembleDebug -PdevInstall
```

The repository CI workflow may run additional checks for core, app, and relay components. Run the relevant checks for the files you change and report any checks you could not run.

## Pull requests
A good pull request should include:
- A clear description of the problem and the proposed change.
- Screenshots or a short recording for visible UI changes, captured from the real app.
- Tests and build results, including failures or limitations.
- Notes about permission, privacy, compatibility, or migration impacts.

## Security and privacy
- Never commit API keys, access tokens, signing credentials, passwords, or personal data.
- Do not weaken permission checks or approval flows without explaining the security impact.
- Follow the instructions in [SECURITY.md](SECURITY.md) when reporting a vulnerability.

## Project identity
Use the product name **DIPANGKAR** consistently. Preserve required Mika and third-party attribution while this project is based on Mika.
