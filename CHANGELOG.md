# UThread 1.0 — first public-release candidate

December 3, 2026

The 1.0 release promotes the working 0.8 / 8.0.16 baseline, without changing its extraction logic.

- Direct scanning, progress display, return to viewer, no automatic JSON download.
- Personal, work and school Teams web domain support.
- Rich text, emojis, GIPHY animations, gallery image recovery and document links from attachment metadata.
- Reactions, replies, inline mentions, system-event placement and timestamp recovery where available.
- Guided onboarding and demo; saved authorization, language and layout preferences.
- Seven languages, three workspace layouts, light/dark mode.
- PDF/JSON export, existing JSON import, media diagnostics and recovery controls.
- Official project links, updated website and privacy policy.

## Known limitations
- Reaction participant names can be incomplete. Missing metadata is flagged; senderless entries are assumed system events by convention.
- Scanning is limited to content loaded/exposed by Teams. History completeness is not guaranteed.
- Some protected media or document links may be unavailable. Use recovery controls only for authorized content.
- PDF is static and cannot preserve animation playback. JSON can preserve captured media and document links; documents themselves are not embedded.
- Translation of unusual technical errors may fall back to English.
- Saved archives are not encrypted by UThread. Preserve them responsibly.

## Version identifiers
Existing listing build: manifest 8.0.17, version_name 1.0. Fresh listing build: manifest 1.0, version_name 1.0. These have the same behavior; the diagnostic build identifier differs. Use only one store listing.
