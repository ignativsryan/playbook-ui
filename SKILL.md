---
name: playbook-ui
description: Design, implement, or audit BlackBerry PlayBook tablet interfaces and application icons using RIM's 2012 version 2.1 guidelines. Use for /playbook-ui, PlayBook-specific questions, or an explicit PlayBook-inspired adaptation. Keep BlackBerry 10 phone conventions separate.
---

# BlackBerry PlayBook UI

**All credit for the original UI guidance belongs to Research In Motion Limited (RIM).** This unofficial skill is an AI-assisted extraction and paraphrase of *BlackBerry PlayBook Tablet UI Guidelines*, version 2.1, published October 30, 2012. Original publication © 2012 Research In Motion Limited. All rights reserved. No affiliation with or endorsement by RIM or BlackBerry is implied.

## How to use the guide

Identify the primary task, device and requested deliverable. For a faithful PlayBook design, use the reference geometry below. For a port, translate physical targets and interactions to the host device. Keep the host's system gestures available and provide a visible way to reach options if there is no bezel. Label these adaptations separately from RIM's recommendations.

Page numbers below match the PDF. When available, consult the optional local copy at `references/playbook-2.1.pdf` or a user-provided copy for the relevant examples. Inspect the pictured application itself for visual comparisons. The publication's heading styles and page margins are document formatting. If the PDF is unavailable, use the guidance here and flag any detail that needs source verification. Avoid inventing exact colors, radii or dimensions from screenshots.

## Layout and navigation (pp. 5–14, 18)

- Start with a 7-inch, 1024 × 600 landscape display at 170 ppi. Keep the layout flexible. Portrait can improve reading, long lists and thumb typing.
- Keep the main task on one canvas where practical. Use adjacent panes for related views. Reserve title bars for orientation within hierarchical data. Skip splash screens unless loading warrants one.
- Place key information high and frequent controls within thumb reach along the sides. Keep fingers and controls clear of the content being manipulated.
- For continuous content such as a map, support panning and zooming. For discrete content such as albums, show a partial next item to signal scrolling. Let a tap open the item directly. Keep infrequent settings in the top menu (example on p. 15).

## Touch and bezel (pp. 12–14, 19–20)

- Aim for 15 px of clearance around controls and screen edges, especially top and bottom. Custom touch targets should measure at least 5.5 mm, or 4 mm for full-width controls. At 170 ppi these round up to 37 px and 27 px respectively. Measure the hit area separately from the visible glyph.
- Map tap to action, double tap to focus, drag or swipe to movement matching finger speed, hold to highlight, pinch to zoom and pivot to rotate. Show cues for available gestures. Hardware supports up to four touch points.
- Distinguish drags inside content from swipes beginning on the bezel. The top reveals options, the bottom shows the application list or minimized applications, and the sides switch applications. Top corners reveal notifications and status. The lower left brings up the keyboard.

## Type and labels (pp. 15–18, 21–24)

- Prefer Myriad at standard width. Use 21 px for normal text and 36 px for titles. Avoid text below 15 px. Paragraph spacing is 2.5 times the font size, about 53 px at 21 px. This value applies between paragraphs.
- Use concise, conversational wording. For English control labels, use title case by default and sentence case for individual checkboxes, radio choices, segments and sentence-like labels. Omit trailing colons. Reserve ellipses for truncation.
- In most languages, place ordinary labels to the left and checkbox or radio labels to the right. For layouts needing translation space, consider labels above fields (p. 33). Consult the word list on pp. 16–18 for period terminology.

## Controls and input (pp. 21–29)

| User intent | Control and behavior |
| --- | --- |
| Perform an action | Button with a short verb. Use a familiar icon when space is tight. |
| Select multiple items | Checkboxes with positive labels. Keep selection separate from the subsequent action. |
| Pick one value | Stable radio group, or a dropdown where space is tight. Selecting a radio choice should not navigate away. |
| Filter the view | Segmented control with related choices in logical order. |
| Change a binary setting | Toggle showing the current state, such as On or Off. Support tap and drag. |
| Browse items | Sectioned lists for groups, tiles for grids, and pickers for ordered values. |
| Adjust a bounded value | Draggable slider. Keep media controls clear of content and the display awake during video. |

Minimize typing. Match the keyboard to each field, suppress prediction for names, addresses such as URLs or email, passwords and phone numbers, and let Enter advance through a form. Show the virtual keyboard on entry for typing-focused tasks unless a physical keyboard is attached. For text selection, support hold or two-finger selection, draggable handles and contextual actions.

## Feedback (pp. 18–20, 29–31)

Show validation near the field. Apply settings immediately when appropriate. Reserve dialogs for urgent status, possible loss, ambiguous choices or required decisions. Use application notifications for relevant new events. Keep action confirmations in context.

For work lasting over two seconds, show accurate progress when measurable and an activity indicator when duration is unknown. Describe the current operation or stage briefly in sentence case.

## Application icons (p. 32)

For a PlayBook launcher icon, export an 86 × 86 px RGB PNG at 72 ppi. The device will not display icons larger than 90 × 90 px. Keep the main subject within 77 × 77 px, with only accessories extending into the buffer. Align the image base 2 px above the canvas bottom. The system supplies the base shadow. Use a head-on, unrotated perspective, centered overhead lighting and a 20 px corner radius for rounded rectangles. Compare the visible subject and baseline next to neighboring icons. These dimensions apply to launcher artwork only.

## Localization (pp. 33–36)

Allow up to 200% expansion for short strings and 40% for text over 70 characters. Check translated layouts and diacritics. Preserve legibility, allow wrapping and use truncation last. Use native language names, keep text out of artwork, and avoid flag-based language selectors. Store complete strings by context. Localize plurals, contact ordering, dates, week starts, numbers, units and currencies.

## Verification

For an audit, pair each material finding with the observed behavior or measurement, source page and practical fix. Distinguish recommendations from device limits. For an implementation, check the rendered result at the intended size, including supported orientations, touch clearance, keyboard overlap and relevant loading states. State what was actually tested.

## Optical review

Apply these five checks to peer icons, controls and repeated UI elements. This is an additional review standard introduced in this skill. Historical platform specifications still apply.

1. **Visually aligned** — compare visible edges, baselines, spacing and internal details across each row and column.
2. **Visually proportional** — preserve natural shapes and balance visual weight, stroke thickness, detail and negative space against the group.
3. **Visually centered** — center each symbol within its container, then center the complete object in its slot. Account for asymmetric details and directional shapes.
4. **Visually the same height** — compare apparent tops and bottoms. Adjust rounded or pointed extremes when they look shorter than flat edges.
5. **Visually the same width** — compare apparent side edges and breathing room independently of height. Redraw narrow or wide forms as needed without stretching them.

Render the set side by side at actual target size, including its smallest export. Compare visible artwork before effects, then inspect the finished result in context. Use guides to catch offsets and remove them for a final visual check. Equal canvases and passing bounds checks alone cannot establish optical balance. Preserve hit areas and intentional hierarchy. Correct outliers and recheck their neighbors. Report any unverified size or deliberate exception.

For launcher icons, retain the prescribed bottom alignment. Balance the subject above that line and disregard the system shadow.
