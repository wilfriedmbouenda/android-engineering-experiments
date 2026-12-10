# KMP Share-or-Keep Scorecard

A 20-minute scorecard to decide, for one module, whether to **share it with Kotlin Multiplatform, pilot it, or keep it native**.

Seven questions, scored 0 to 2. Two gates. Three results.

**Status:** v1.0. Not yet applied to a real module.

## Who it is for
For mobile teams that have an Android app and an iOS app and are moving toward Kotlin Multiplatform. Use it at the step where you decide, module by module, what to share and what to keep native.

It covers the decision step only. It does not cover the migration itself.

## Read this first
- This is a heuristic, not a validated method. The criteria, gates and thresholds are my own design.
- It has not been applied to a real module yet. Treat the first runs as experiments and tell me what breaks.
- It scores sharing logic only. Sharing UI is a separate decision, not covered here.
- The example app (Pantry) and its modules are fictional. The scores are illustrative.

## What is in this folder
- [how-to-use.md](how-to-use.md): the 20-minute method
- [criteria.md](criteria.md): the seven criteria, with anchors for 0, 1 and 2
- [scorecard-template.md](scorecard-template.md): a fill-in copy
- [examples.md](examples.md): two worked examples (fictional app)
- [ios-conversation-prompts.md](ios-conversation-prompts.md): questions for your iOS counterpart

The PDF and the spreadsheet are in the Releases (tag `kmp-share-or-keep-scorecard-v1.0`).

## License and feedback
CC BY 4.0. Use it, change it, share it, and credit Wilfried.
Questions, scores that felt wrong, criteria I missed: open a Discussion or an issue.
