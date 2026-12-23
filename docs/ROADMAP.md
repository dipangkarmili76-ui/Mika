# DIPANGKAR roadmap

This roadmap separates the current inherited Mika foundation from planned DIPANGKAR work. A roadmap item is not a shipped feature until it is implemented, tested, and documented.

## Current foundation
- Android application based on the open-source Mika project.
- Existing chat, browsing, file, voice-input, and Android-agent capabilities, subject to device compatibility and configuration.
- GitHub Actions workflows for repository checks and a manually triggered development APK.
- DIPANGKAR repository logo, banner, and visual identity guidelines.

## Branding and release readiness
- [x] Add DIPANGKAR repository logo and banner.
- [x] Add visual identity guidelines.
- [x] Update repository overview and Android launcher app label.
- [ ] Review all user-visible app strings and onboarding screens for consistent DIPANGKAR branding.
- [ ] Replace launcher icon and verify adaptive icon behavior on Android.
- [ ] Add and verify a branded splash screen.
- [ ] Capture genuine screenshots from a successfully built app.
- [ ] Publish a tested, versioned release APK with checksums and release notes.

## Product development
- [ ] Review and refine the mobile UI while preserving existing agent functionality.
- [ ] Improve coding workflows, code review, and safe file-edit approvals.
- [ ] Improve provider configuration, diagnostics, and fallback behavior.
- [ ] Develop the “Hey DIPANGKAR” wake-phrase experience and verify background behavior on supported devices.
- [ ] Evaluate offline/local model support against real device memory and performance limits.
- [ ] Add clear privacy disclosures and user approval for sensitive actions.

## Quality and security
- [ ] Keep automated tests and Android lint checks passing.
- [ ] Review permissions and data flows before each release.
- [ ] Audit third-party licenses and dependency updates.
- [ ] Test installation, upgrade, and rollback paths on real Android devices.

## Release principles
- Do not describe planned work as implemented.
- Do not publish an APK until its workflow has completed successfully.
- Do not commit API keys, signing keys, passwords, or private user data.
- Preserve upstream Mika attribution and all applicable licenses.
