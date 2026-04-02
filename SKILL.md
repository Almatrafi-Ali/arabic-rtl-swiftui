---
name: arabic-rtl-swiftui
description: Use when building or fixing Arabic-first SwiftUI/iOS interfaces, especially when Arabic text appears visually left-aligned, rows are composed incorrectly in RTL, arrows point the wrong way, or controls and labels sit on the wrong sides of the screen.
---

# Arabic RTL SwiftUI

Use this skill for Arabic SwiftUI screens that should feel natively RTL, not just translated.

## When To Use

Use this skill when:

- A SwiftUI screen is primarily Arabic
- The app or screen uses RTL layout
- Arabic titles, subtitles, card copy, or row text look visually left-aligned
- Steppers, chevrons, timers, metrics, or status chips appear on the wrong side
- Back arrows or disclosure arrows do not match Arabic direction
- A screen needs visual RTL QA after implementation

## Core Rule

First check whether the app already forces RTL, for example:

```swift
.environment(\.layoutDirection, .rightToLeft)
```

If the screen already runs in RTL, anchor Arabic text blocks with:

```swift
.frame(maxWidth: .infinity, alignment: .leading)
.multilineTextAlignment(.leading)
```

In an RTL container, `leading` usually maps to the visual right edge. Do not blindly switch Arabic text to `.trailing` if the app already sets RTL globally.

Do not add a second local:

```swift
.environment(\.layoutDirection, .rightToLeft)
```

to an individual screen unless there is a specific reason. If the app root already enforces RTL, a local override can flip row behavior in unexpected ways and move controls to the wrong side.

Before fixing any screen, run a visual sentinel check:

1. Put a full-width Arabic text block on the screen:

```swift
Text("اختبار")
    .frame(maxWidth: .infinity, alignment: .leading)
    .multilineTextAlignment(.leading)
```

2. Inspect the result visually.

- If it lands on the visual right, the screen is behaving as RTL.
- If it lands on the visual left, the screen is not effectively RTL yet.

Do not start row-level fixes until this sentinel check passes. If it fails, first fix the screen-level layout direction.

## Arabic Text Blocks

For Arabic headings, subtitles, descriptions, and card content:

- Give the text block full available width
- Anchor it with `alignment: .leading`
- Use `multilineTextAlignment(.leading)` for multi-line copy
- Keep centered text only when the design clearly intends centered text

Common pattern:

```swift
VStack(alignment: .leading, spacing: 8) {
    Text(title)
    Text(subtitle)
}
.frame(maxWidth: .infinity, alignment: .leading)
```

## Arabic Row Composition

For Arabic rows, treat layout as two zones:

- Main text content on the visual right
- Secondary control or accessory on the visual left

Typical accessories:

- `Stepper`
- Duration or metrics
- Status chip
- Disclosure chevron
- Number badge

Keep a `Spacer()` between the text block and the accessory. The exact child order can still vary depending on the project's RTL behavior, so always verify visually in Simulator after coding.

Before sweeping a whole screen, test one sentinel row first.

Example row shape:

- main Arabic text block
- `Spacer()`
- accessory such as a chip, stepper, or chevron

Then verify visually:

- text must be at the far Arabic edge
- accessory must be on the opposite edge
- there must be visible empty space between them

Only after that sentinel row is correct should you apply the same pattern across the screen.

Target result:

- Text block owns the flexible width
- Accessory stays pinned to the opposite edge
- The row does not collapse toward the center

Important: do not "mirror the code" mechanically. Mirror the visual result.

For example, if the desired Arabic row is:

- text block on the visual right
- stepper or control capsule on the visual left

then build toward that result and verify it visually. If the control ends up on the right, do not keep the change just because the code "looks RTL".

## Local Control Direction

Some compound controls should keep their own internal direction even inside Arabic screens.

Examples:

- plus/minus capsules
- numeric steppers
- playback or segmented control clusters when the design depends on a fixed internal order

In those cases, keep the whole control on the correct Arabic side of the row, but consider forcing the control itself to:

```swift
.environment(\.layoutDirection, .leftToRight)
```

if its internal order becomes visually wrong.

For controls with an internal left/right order, verify both:

- the control is on the correct side of the Arabic row
- the control's internal symbols are in the intended order

These are separate checks.

## Navigation And Arrows

In Arabic screens:

- Back arrows should point to the right
- Top back buttons should sit in the Arabic-appropriate side of the header
- Disclosure arrows that open details should remain on the opposite edge from the text block

Do not assume the default arrow direction is correct.

## Cards

For Arabic cards:

- Card title, description, and supporting copy should be anchored with full-width leading alignment
- Chips inside the card should follow the intended design, but the text stack itself should still be visually right-aligned
- If a card has a metric column and a content column, the content column belongs on the visual right unless the design explicitly says otherwise

## Common Failure Modes

Watch for these recurring mistakes:

- Arabic text uses its intrinsic width only, so it floats somewhere in the middle or looks left-aligned
- The developer uses `.trailing` in a globally RTL app and accidentally pushes Arabic content left
- The row has no `Spacer()`, so text and controls bunch together
- A number badge or stepper is correct, but the main text block is not actually pinned to the right
- A back arrow points left in an Arabic flow
- A bottom CTA touches screen edges because it is not placed with a proper inset
- A local RTL override is added inside an app that already runs RTL globally
- The developer matches code symmetry instead of matching the actual visual Arabic result
- A compound control like plus/minus is placed on the correct side of the row but its internal order becomes reversed

## Visual QA Checklist

Do not stop after changing shared components. Check each affected screen visually.

Verify:

- Page title
- Subtitle or helper copy
- Card titles
- Card descriptions
- Row titles
- Row subtitles
- Metric labels and values
- Disclosure arrows
- Back arrows
- Bottom primary CTA spacing
- Whether the screen already inherits RTL from the app root
- Whether any local `layoutDirection` override is causing the row to flip incorrectly
- Whether compound controls such as plus/minus need their own local LTR direction
- Whether a full-width Arabic sentinel text block lands on the visual right before any detailed fix is accepted
- Whether a sentinel row has real empty space between the main text block and the accessory

If a row includes both text and an accessory, confirm the text is visually right and the accessory is visually left.

## Working Style

When fixing Arabic UI:

1. Determine whether the app already enforces RTL globally
2. Fix the text block width and alignment first
3. Fix row composition second
4. Fix arrow direction and edge placement third
5. Run a visual RTL QA on every affected screen

Do not assume “RTL is enabled” means the screen is already correct.
