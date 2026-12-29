---
title: Guides
description: Usage guides for ShieldIOStaticBadge, ShieldIODynamicBadge, and SimpleIconBadge custom elements.
---

# Guides

`shieldsio-elements` registers three custom HTML elements backed by Shields.io:

| Element | Class | Purpose |
| --- | --- | --- |
| `<shieldio-badge>` | `ShieldIOStaticBadge` | Static label/message badges |
| `<shieldio-badge-dynamic>` | `ShieldIODynamicBadge` | Live JSON, XML, or YAML query badges |
| `<simpleicon-badge>` | `SimpleIconBadge` | Branded Simple Icons badges with automatic logo contrast |

## Common attributes (`ShieldIOStaticBadge` and `ShieldIODynamicBadge`)

| HTML attribute | TypeScript property | Description |
| --- | --- | --- |
| `label` | `label` | Left-hand-side text |
| `logo` | `logo` | Shields.io logo slug |
| `color` | `color` | Right-hand-side background color |
| `logocolor` | `logoColor` | Logo foreground color |
| `labelcolor` | `labelColor` | Left-hand-side background color |
| `logowidth` | `logoWidth` | Horizontal space reserved for the logo |
| `badgestyle` | `badgeStyle` | Badge style (`plastic`, `flat`, `flat-square`, `for-the-badge`, `social`) |

## Available guides

- [Static Badges](static-badge.md) — Configure `<shieldio-badge>` with `message` and common styling attributes.
- [Dynamic Badges](dynamic-badge.md) — Query remote JSON, XML, and YAML documents with `<shieldio-badge-dynamic>`.
- [Simple Icons Badges](simple-icon-badge.md) — Render Simple Icons badges with automatic WCAG contrast via `<simpleicon-badge>`.
