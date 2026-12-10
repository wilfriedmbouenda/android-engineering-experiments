# The seven criteria

Score each 0, 1 or 2. A higher score means easier and safer to share.

## 1. Platform API coupling (Gate 2)
**How much of this module talks directly to platform APIs?**

- **0:** Core behavior depends on platform APIs (camera, sensors, OS permissions, background work).
- **1:** Some platform calls, but behind a few narrow interfaces.
- **2:** Pure logic and data. Platform needs are tiny or already abstracted.
- *Evidence to look for:* Platform imports in the module; the interfaces it needs from the OS.

## 2. Logic vs UI weight
**Is the value of this module in rules and data, or in screens?**

- **0:** Mostly UI and navigation.
- **1:** A mix of rules and UI.
- **2:** Mostly rules, state and data.
- *Evidence to look for:* A rough split of files or lines; where the bugs come from.

## 3. Same behavior on both platforms (Gate 1)
**Is it meant to behave the same on Android and iOS?**

- **0:** Product intent or platform conventions differ.
- **1:** Same in most flows, with a few intentional differences.
- **2:** Same rules, same results, on purpose.
- *Evidence to look for:* The spec; past parity bugs; what the iOS team says.

## 4. Change frequency
**When this changes, do both platforms need the same change?**

- **0:** Rarely changes, or the platforms change it differently. Little to save.
- **1:** Changes sometimes, mostly together.
- **2:** Changes often, and both platforms need each change.
- *Evidence to look for:* The last six months of history on both platforms.

## 5. Ownership and review (Gate 2)
**Who owns it, and who can review a change on both sides?**

- **0:** No clear owner, or nobody can review the other platform's side.
- **1:** One owner. The other side can review with help.
- **2:** A named owner or a shared team. Both sides can review.
- *Evidence to look for:* Names. If you cannot write two names, it is a 0.

## 6. iOS consumption surface
**How big is the API the iOS app has to use?**

- **0:** Wide, with types that need wrapper code to feel natural in Swift.
- **1:** Moderate. A thin wrapper layer is needed.
- **2:** A handful of entry points with simple types.
- *Evidence to look for:* The public API list; a sketch of one Swift call site.

## 7. Exit cost
**If sharing does not work out, how hard is going back?**

- **0:** Hard. Other code depends on it and both sides would be rewritten.
- **1:** Moderate. Some rework, but contained.
- **2:** Easy. It sits behind an interface and a native version can be restored.
- *Evidence to look for:* What depends on it; whether a native version still exists.
