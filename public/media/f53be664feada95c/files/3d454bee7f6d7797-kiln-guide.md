# Show what the app does before asking users to sign up

Researched 2026-12-01.

## Strengths and best use

CleanPlate's example makes the product visible before sign-up. A short preview can answer what the app does and give new users a concrete reason to take the next step. Show the actual outcome of one task, such as generating a grocery list from a meal plan.

## What the example establishes

The updated screen changed both the demonstration and the value proposition. The reel gives no baseline or controlled result, so the effect on sign-ups remains unknown. Apple recommends letting people safely try a feature where practical and making onboarding skippable. [CleanPlate listing](https://apps.apple.com/us/app/cleanplate-meal-planner/id6792413928) - [Apple onboarding guidance](https://developer.apple.com/design/human-interface-guidelines/onboarding)

## Design the first screen

Put one clear action beside a muted sample preview. Provide a static equivalent and honor reduced-motion preferences. Give people control over a persistent loop. If a safe interactive sample is feasible, let people complete it with example data and ask for an account at the point where saving or syncing needs one. Measure startup and accessibility along with conversion. [Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html) - [Reduced motion](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion)

## Project idea

Test a static preview against a muted demonstration with identical copy and buttons. Assign first-time users consistently to a variant. Measure the proportion of assigned users who complete one useful action within a predeclared window. Track sign-up as an intermediate event, handle duplicate events, and review startup time and user feedback before choosing a variant.

## Reusable prompt

```text
Design a first-screen preview for this product. Hold copy, layout, and the call to action steady across variants. Include reduced motion, a static fallback, a measurable first useful action, and a plan to check that the preview does not slow access.
```


## Original sources
- https://www.instagram.com/reel/DgOGabCyExS/
