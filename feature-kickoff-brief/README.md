# Feature Kickoff Brief

A two-page brief to start a mobile feature, and a weekly check to steer it. Version 1.1.

For Android engineers and feature leads. The idea works for any mobile feature.

## Download

- [PDF, 7 pages](https://github.com/wilfriedmbouenda/android-engineering-experiments/releases/download/feature-kickoff-brief-v1.1/Mobile-Feature-Kickoff-Brief-v1.1.pdf)
- [PDF and markdown files (zip)](https://github.com/wilfriedmbouenda/android-engineering-experiments/releases/download/feature-kickoff-brief-v1.1/feature-kickoff-brief-v1.1.zip)
- Or read and copy the markdown files in this folder. See below.

The [release page](https://github.com/wilfriedmbouenda/android-engineering-experiments/releases/tag/feature-kickoff-brief-v1.1) has both downloads and the release notes.

## What it is

A feature often starts from a ticket and a design. Neither shows what is out of scope, what you need from backend and when, what old app versions will do, how the release fits the train, or what could go wrong. Those questions tend to appear mid-build, when changing course costs the most.

The brief puts them on two pages before the first pull request. Once it is filled in, it becomes the feature owner's control sheet: you check it every week against what is actually happening.

## Use it, or skip it

Use the full brief when at least two of these are true. This is a rule of thumb, not a validated threshold.

- The feature breaks into about five or more subtasks, or more than one person works on it.
- You depend on someone outside your own team.
- It changes behavior that is already released: old app versions, existing data, a flag or rollout, the release train.
- The ticket leaves scope open.
- You can name a way it could go wrong and you do not know how you would notice.

Skip it when the ticket is clear, has one to three subtasks, needs nothing from outside your team, and surprises are unlikely.

## Files

| File | What is in it |
|---|---|
| [operating-guide.md](operating-guide.md) | When to use or skip the brief, and the weekly check-in routine. |
| [kickoff-brief-template.md](kickoff-brief-template.md) | The brief itself: eight sections, status columns, check-in log. |
| [example-shared-shopping-lists.md](example-shared-shopping-lists.md) | A filled-in example for a fictional app, with two sample check-ins. |

The PDF has all of this in one document.

## Status

Version 1.1. I have not run it on a real feature yet, so treat it as an experiment. Tell me what works and what does not: open a [Discussion](https://github.com/wilfriedmbouenda/android-engineering-experiments/discussions) or an [issue](https://github.com/wilfriedmbouenda/android-engineering-experiments/issues), or send a pull request.

Licensed under [CC BY 4.0](../LICENSE).
