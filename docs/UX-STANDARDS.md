# UI and UX Standards

These rules apply to all new and modified user interfaces in this repository. Follow them when designing, implementing and reviewing UI, including AI-generated UI.

**Design for the user's task, not for the appearance of complexity. Simplify without removing information or functionality the user needs.**

## 1. Write less

- Remove copy that does not help the user understand, decide or act.
- Use plain, direct, familiar language. Prefer one clear term per concept and use it consistently.
- Use sentence case for headings and labels. Reserve uppercase for short labels or genuine acronyms.
- Do not invent playful headings, decorative numbering (`01`, `02`), gratuitous separators, slogans, eyebrow labels or repetitive section descriptions.
- Name actions explicitly: "Create event", "Save changes", "Send invitation" — not "Submit", "Proceed" or "Click here" when the outcome can be named.
- Do not expose internal system terminology, implementation details or technical jargon unless users need them for their work.
- Move nonessential explanations into contextual help or progressive disclosure. Never hide essential instructions, risks, validation or prerequisites in a tooltip.
- Do not repeat the page title, field label or action in supporting text unless it adds new information.
- Use meaningful empty states that explain what is missing and, where appropriate, what to do next.

## 2. Design less

- Start with typography, spacing, alignment and hierarchy before introducing visual decoration.
- Avoid decorative gradients, glowing borders, pulsing dots, excessive shadows, ornamental icons and arbitrary left-accent borders in functional UI.
- Do not turn every paragraph, metric or list into a card. Prefer an appropriate flat layout, list, table or section.
- Avoid nested cards, nested borders and containers that serve no functional purpose.
- Use borders and dividers sparingly to clarify meaningful boundaries.
- Do not create KPI tiles unless the metric is genuinely important to the user's decision.
- Use the product's existing brand palette, typography, spacing tokens and component system.
- Use semantic colour, badges and emphasis selectively for meaningful states, exceptions or priorities. Avoid badges for routine defaults if they add no value.
- Never rely on colour alone to communicate meaning; pair it with a readable label, symbol or other cue.
- Do not add icons merely for decoration. Keep familiar icons where they improve recognition or communicate an action.
- Prefer restrained motion that communicates feedback, transition or progress. No distracting animation or layout shifts.

## 3. Make hierarchy obvious

- Establish one principal purpose and focal point per view.
- Make the most important content or task immediately recognisable.
- Use one dominant, filled primary action per task or decision context. Use quieter secondary actions for alternatives.
- Do not give every heading, value, control or action the same visual weight.
- Give the user enough context to make a decision, but prioritise information by relevance rather than availability.
- Use typography consistently: clear titles, readable supporting text and restrained emphasis. Avoid making entire sections bold.
- Keep critical actions, warnings and data visible without forcing the user to hunt for them.
- Reveal secondary detail progressively rather than displaying everything at once.

## 4. Space and alignment matter

- Keep related elements together. Use more space between unrelated groups than within a group.
- Put controls and labels close to the content they govern.
- Use the existing spacing scale, predictable alignment and consistent content margins.
- Avoid excessive whitespace that separates related information, as well as cramped layouts that obscure hierarchy.
- Align comparable content so it can be scanned and compared easily.
- Preserve sufficient space for legible text, wrapping, touch targets and interaction states.
- Match interface density to the task. A working data table can be compact; a decision or onboarding flow may need more breathing room.

## 5. Make it easy to use

- Make an interactive row clickable across its meaningful hit area when opening or selecting that row is its purpose. Provide an obvious affordance before hover and preserve distinct nested actions.
- Ensure interactive elements work with a keyboard, touch and pointer. Do not make hover the only way to discover an action.
- Use familiar interaction patterns. Do not invent custom controls without a clear user need.
- For long preview lists, show a useful subset and provide "Show more" or "View all". For large working datasets, use appropriate search, filtering, pagination or accessible virtualisation.
- Preserve tabs, filters, sorting and pagination in the URL where shareable and restorable web views benefit from it. Do not put sensitive data or transient input in the URL.
- Retain user context when navigating back, updating an item or returning from a detail view.
- Avoid nested modals. Use a single focused dialog, drawer or dedicated page according to task complexity.
- Do not shift the layout on hover, focus, selection, loading or status changes.
- Prefer sensible defaults, forgiving inputs, clear inline validation and recoverable actions.
- Use confirmation or undo for consequential actions as appropriate. Do not add confirmation friction to routine, reversible actions.
- Provide useful feedback for loading, success, failure, disabled controls and empty results. Do not silently fail or claim success before an operation completes.

## 6. Be consistent

- Inspect the existing application, design system and sibling views before creating anything new.
- Reuse existing components, patterns, layout primitives, tokens and terminology. Extend shared components thoughtfully rather than cloning them.
- Use semantic HTML or native platform controls where possible.
- Keep similar actions, statuses, fields and navigation in predictable locations across related views.
- Reserve monospace for code, technical identifiers and other genuinely machine-readable content. Use tabular numerals when aligning numeric data.
- Do not introduce a new colour, font, icon library, component variant or interaction pattern without a clear reason.
- Fix inconsistencies at the appropriate shared layer when safe, without introducing unrelated redesigns.

## 7. Accessibility and robustness are not optional

- Use meaningful headings, accessible names, visible labels, appropriate roles and logical reading and focus order.
- Keep focus indicators visible and ensure controls can be operated without a mouse.
- Target WCAG 2.2 AA for web interfaces, including readable contrast and accessible interaction.
- Support narrow screens, zoom, text wrapping, longer labels, realistic data and relevant device sizes.
- Keep touch targets usable and respect reduced-motion preferences.
- Handle real application states: loading, empty, error, partial data, long content, permissions and success.
- Preserve security, privacy, permissions, data accuracy and existing functionality when simplifying a UI.

## 8. Apply the rules with judgement

These are defaults for functional product UI, not a requirement to make every product visually identical.

Marketing pages, branded onboarding, creative experiences and games may legitimately use expressive typography, illustrations, gradients, animation or richer visual treatments when they serve an explicit purpose. Domain-specific screens may also need higher information density or multiple distinct action contexts.

Preserve the product's existing visual identity and intentional design direction. If a rule needs an exception, justify it in terms of user needs, task requirements, accessibility or product identity. Do not use this document to override explicit product requirements.

## 9. Implementation workflow for coding agents

Before editing:
- Identify the user, their immediate task and the intended outcome.
- Inspect relevant repository instructions, existing screens, components and tokens.
- Decide what information and controls are necessary, what can be secondary and what can be removed.

While implementing:
- Start with the simplest functional structure.
- Reuse the established UI patterns and preserve existing behavior.
- Prefer removing unnecessary UI over adding new UI to explain it.
- Implement the required states, interactions and accessibility alongside the default view.

Before delivering:
- Review the actual rendered interface at relevant viewport sizes where the environment supports it.
- Verify core actions, navigation and state changes. Check for regressions, overflow, clipping and layout shifts.
- Use realistic content and test non-happy-path states.
- Perform the final review below and fix issues within the scope of the change. Disclose material limitations if a check cannot be performed.

## Final UI review checklist

- [ ] Is the user's primary task apparent immediately?
- [ ] Is every visible piece of copy necessary, clear and actionable?
- [ ] Is there a clear focal point and one dominant action per task context?
- [ ] Can any card, border, badge, icon or decorative element be removed?
- [ ] Are related elements grouped and controls positioned near what they affect?
- [ ] Are labels, actions, states and reusable components consistent?
- [ ] Are defaults visually quiet and meaningful exceptions easy to notice?
- [ ] Are interactions discoverable, accessible and predictable across input methods?
- [ ] Does the interface handle realistic content, responsive layouts and edge cases?
- [ ] Has functionality, essential context and accessibility been preserved?

**Final test:** If an element does not improve understanding, navigation, action, feedback, accessibility or the intended product experience, remove it.

---

Adapted from the UI simplification principles attributed to Gokhan Egri and Grant Evans in the supplied reference, with additional implementation, accessibility and review guidance for shared repositories.
