# Syntax Keyboard Release Notes

**Syntax Keyboard** by **Syntax Development**  
(Based on PixelBoard core)

---

> Original detailed changelogs below are from the PixelBoard base that this project is built upon.  
> Future Syntax Keyboard specific changelogs will be added here as new features are released.

---

# PixelBoard Stable Release (Patch v1.3.6 / Gboard v18.6.3.100)

## Summary
PixelBoard v1.3.6 brings critical fixes for suggestion strip candidate rendering, emoji slot positioning, Morphe Manager bundle version metadata, and Advanced Settings stability:

* **Candidate Suggestion Strip Restored**: Fixed an issue where the suggestion strip would appear completely blank when typing. Unified bytecode hook signatures for `LatinFixedCountCandidatesHolderView.D` across all runtime targets.
* **Emoji Right Slot Placement**: Refined candidate slot index assignment (`candidate.l = i`). Primary word auto-completions now reliably occupy **Slot 1 (Center)**, while contextual emoji predictions are placed in **Slot 2 (Right)**, preventing emojis from displacing primary word completions.
* **Morphe Manager v1.3.6 Manifest Sync**: Corrected `META-INF/MANIFEST.MF` inside `.mpp` patch bundles so Morphe Manager properly identifies and displays version `1.3.6` (resolving the issue where it previously showed `1.3.5`).
* **Advanced Settings Crash Resolution**: Restored all extension Android resource `R` classes (`R`, `R$string`, `R$color`, `R$drawable`) in extension DEX runtime and added null safety guards in preference hooks, completely eliminating crashes when launching Advanced Settings (`GboardPatchesSettingsActivity`).
* **Safe Haptic Feedback Hook**: Hardened haptic feedback invocation (`performHapticFeedback`) across devices and custom themes to prevent null pointer or context crashes.
* **Android 17 / Pixel 8 Pro Verified**: Tested and verified zero-crash installation and smooth operation on Android 10 through Android 17 (tested on Google Pixel 8 Pro).
* **Screen Rotation Grace Period for Rambler Voice Dictation**: Maintains continuous voice typing across device orientation changes by introducing a 1.5s grace period during display rotation, preventing sessions from abruptly aborting.
* **Speech Diff Preservation for Voice Edits**: Retains speech diffs for voice replacements and mid-sentence voice commands.
* **Strict Language Enforcement & Anti-Drift**: Disabled proactive parallel ASR and seamless fallback in Rambler stock policy to prevent voice dictation from unintentionally switching languages.
* **Eliminate Text Duplication on Dictation Start**: Fixed an issue where starting dictation in an editor containing pre-existing text would duplicate text at the cursor.
* **AI Writing Tools Connectivity Fix**: Repaired request timeout and prompt template evaluation.
* **Direct Boot & Secure Storage Safety**: Added user unlock state checks.
* **Enhanced Clipboard Retention & 100-Item Cap**.

---

## Compatibility

| Specification | Details |
| :--- | :--- |
| **Base App** | Google Keyboard (`com.google.android.inputmethod.latin`) |
| **Architecture** | `arm64-v8a` |
| **Android Version Support** | Android 10 (API 29) through Android 17 |
| **Root Required** | **No** (Standalone coexistence) |

---

**Syntax Keyboard** — by **Syntax Development**  
Credits to original PixelBoard developers — see [CREDITS.md](CREDITS.md)
