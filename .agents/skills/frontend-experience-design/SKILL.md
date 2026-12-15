---
name: frontend-experience-design
description: >-
  Agent-only foundation for front-end product work that should look polished, interactive, and brand-aware by default.
  Load before scoping or briefing any website, app, dashboard, landing page, visualization, marketing page, or UI-heavy feature, unless the captain explicitly asks for a plain or headless implementation.
  Owns the default open-source UI/UX Pro Max-inspired quality bar, Framer Motion interaction standard, UX copy expectations, accessibility boundaries, and when to require real media, motion, or design-system primitives in the worker instructions.
user-invocable: false
metadata:
  internal: true
---

# frontend-experience-design

Use this before scoping or briefing any front-end product work that the captain expects humans to see or interact with.
This skill converts the captain's standing preference into task-specific worker instructions.
It is not a mandate to add animation to CLI tools, APIs, invisible infrastructure, or plain documentation.

## Default outcome

Front-end work should ship with a polished experiential foundation unless the captain asks for a plain implementation.
The default is a credible product interface with visual hierarchy, tasteful motion, useful microcopy, responsive layout, keyboard and screen-reader access, and clear empty, loading, error, and success states.
Do not let a working page look like a wireframe unless the task explicitly asks for a wireframe.

## Open-source boundary

Prefer open-source libraries and local assets.
Do not add paid services, paid APIs, proprietary component services, or API-key-gated design tools as a default.
If a paid or key-gated tool would materially improve the result, present it as an optional upgrade and keep the base implementation useful without it.
For React motion, prefer Framer Motion or its current package name when the project already accepts that dependency.
For visual systems, prefer the project's existing stack first, then open primitives such as Tailwind CSS, CSS modules, shadcn/ui, Radix UI, or hand-authored CSS tokens when appropriate.

## Skill sources to apply

Use UI/UX Pro Max-style principles as inspiration, not as a required runtime dependency.
This means strong art direction, coherent palettes, typography pairing, spacing rhythm, component hierarchy, polished calls to action, and a design concept tied to the product's domain.
Use Framer Motion-style principles for interaction when React animation is appropriate.
This means variants, layout transitions, gesture feedback, scroll-linked reveals, springs, and restrained choreography that supports the user's task.
Do not include 21st.dev Magic in the default stack because it requires an API key.

## Briefing requirements

When a worker is implementing a visible front-end feature, include these task-specific requirements in its instructions:

- Establish a named design direction tied to the product domain, audience, and emotional goal.
- Use the existing design system if one exists, and extend it through tokens or reusable components rather than one-off styling.
- Add motion only where it clarifies state, gives tactile feedback, guides attention, or makes exploration more engaging.
- Connect interactions across the page instead of isolating animation in one decorative widget when the product benefits from a more immersive experience.
- Include real or realistic media when realism matters, using properly licensed local or open assets and visible attribution when required.
- Write crisp product copy, labels, empty-state text, and calls to action that match the audience.
- Verify responsive behavior on mobile and desktop.
- Preserve accessibility with semantic structure, focus states, reduced-motion support where feasible, useful alt text, and sufficient contrast.
- Avoid childish, generic, template-like, or gratuitous effects when the desired product tone is mature, premium, or professional.

## Interaction standards

Motion should feel intentional and product-specific.
Use choreography vocabulary from the domain when it helps the concept, such as a guided tour, orbiting controls, spotlight reveal, timeline scrub, map drift, stage transition, or data-driven rhythm.
Prefer a few connected interactions over many unrelated effects.
Make state changes visible: selection, filtering, city or context switches, card expansion, navigation, and successful actions should each have a tasteful transition.
Keep animation performance simple and robust: transform and opacity first, layout transitions when useful, no heavy canvas or video unless the task calls for it.
Respect `prefers-reduced-motion` when the interaction is not essential.

## Realism and media

If the product depends on realism, do not fake it with childish drawings unless the brand calls for illustration.
Use real photography, video, recorded product imagery, high-quality generated SVG, or data-driven visualization according to the task.
Verify license terms before placing third-party media into the project.
Record required attribution in the UI, README, or other project-appropriate surface.
Never invent a real school, venue, event, testimonial, customer, credential, or availability claim for production behavior.
Mock data is fine for demos, but label it as mock data.

## When not to apply

Do not expand scope for a bug fix that only needs a small visual correction.
Do not introduce a new UI framework into a mature project without a clear fit and migration boundary.
Do not add animation if it harms accessibility, performance, or the product's tone.
Do not make public factual claims about live events, businesses, prices, or schedules without a real data source.
