---
_layout: landing
title: shieldsio-elements
description: Zero-dependency TypeScript ES2020 Web Components and helpers for Shields.io static, dynamic, and Simple Icons badges.
---

# shieldsio-elements

Zero-dependency ES2020 TypeScript Web Components for rendering [Shields.io](https://shields.io/) badges directly in HTML. Each custom element encapsulates an `<img>` inside an open Shadow DOM root and updates automatically when observed attributes change.

## Highlights

- **Static badges (`<shieldio-badge>`):** Render custom label, message, color, logo, and style badges via `ShieldIOStaticBadge`.
- **Dynamic badges (`<shieldio-badge-dynamic>`):** Query live JSON, XML, or YAML endpoints directly through Shields.io via `ShieldIODynamicBadge`.
- **Simple Icons badges (`<simpleicon-badge>`):** Display branded badges from the `SimpleIcons` catalog with automatic WCAG luminance contrast selection for `logoColor`.
- **Full TypeScript support:** Augments `HTMLElementTagNameMap` with strongly typed getters, setters, and `BadgeStyle` / `DynamicDataType` / `SimpleIcons` enums.

## Installation

```bash
npm install shieldsio-elements
```

```bash
pnpm add shieldsio-elements
```

## Quick start

Import the library once to register all three custom elements:

```ts
import 'shieldsio-elements';
```

Then use the custom elements directly in HTML:

```html
<shieldio-badge label="Build" message="passing" color="brightgreen"></shieldio-badge>
<simpleicon-badge logo="GitHub"></simpleicon-badge>
```

## Documentation

- [Guides Overview](guides/index.md) — Shared badge attributes and badge styles.
- [Static Badges (`ShieldIOStaticBadge`)](guides/static-badge.md) — Using `<shieldio-badge>` in HTML and TypeScript.
- [Dynamic Badges (`ShieldIODynamicBadge`)](guides/dynamic-badge.md) — Querying JSON, XML, and YAML data sources with `<shieldio-badge-dynamic>`.
- [Simple Icons Badges (`SimpleIconBadge`)](guides/simple-icon-badge.md) — Rendering branded icons and automatic logo contrast with `<simpleicon-badge>`.
- [API Reference](api/index.md) — Generated TypeScript API documentation.
