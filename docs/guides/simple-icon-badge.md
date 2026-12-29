---
title: Simple Icons Badges
description: Render branded Simple Icons badges with automatic contrast using the simpleicon-badge custom element and SimpleIconBadge class.
---

# Simple Icons Badges (`SimpleIconBadge`)

`<simpleicon-badge>` (`SimpleIconBadge`) renders a branded badge for any icon in the bundled `SimpleIcons` catalog. It looks up the brand's official display title and hex color from `icons` and computes WCAG relative luminance automatically to choose `"000000"` or `"FFFFFF"` for `logoColor` (omitted when `badgestyle="social"`).

## Attributes

| HTML attribute | TypeScript property | Description |
| --- | --- | --- |
| `logo` | `logo` | A `SimpleIcons` enum key or slug present in `icons` |
| `badgestyle` | `badgeStyle` | Badge style (`BadgeStyle`: `plastic`, `flat`, `flat-square`, `for-the-badge`, `social`) |

## HTML example

```html
<simpleicon-badge logo="GitHub"></simpleicon-badge>
<simpleicon-badge logo="TypeScript" badgestyle="for-the-badge"></simpleicon-badge>
```

## TypeScript example

```ts
import { BadgeStyle, SimpleIconBadge, SimpleIcons } from 'shieldsio-elements';

const badge = document.createElement('simpleicon-badge') as SimpleIconBadge;
badge.logo = SimpleIcons.GitHub;
badge.badgeStyle = BadgeStyle.FlatSquare;

document.body.appendChild(badge);
```

If `logo` is omitted or does not match an entry in `icons`, the inner `<img>` `src` attribute is removed cleanly.
