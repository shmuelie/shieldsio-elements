---
title: Static Badges
description: Render static Shields.io badges using the shieldio-badge custom element and ShieldIOStaticBadge class.
---

# Static Badges (`ShieldIOStaticBadge`)

`<shieldio-badge>` (`ShieldIOStaticBadge`) renders a static Shields.io badge from `https://img.shields.io/static/v1`.

## Required attribute

- `message` (`element.message`): The right-hand-side badge text. If `message` is omitted or cleared, the inner image source is cleared.

## HTML example

```html
<shieldio-badge
  label="Status"
  message="passing"
  color="brightgreen"
  badgestyle="flat-square"
></shieldio-badge>
```

## TypeScript example

```ts
import { BadgeStyle, ShieldIOStaticBadge } from 'shieldsio-elements';

const badge = document.createElement('shieldio-badge') as ShieldIOStaticBadge;
badge.label = 'License';
badge.message = 'MIT';
badge.color = 'blue';
badge.badgeStyle = BadgeStyle.ForTheBadge;

document.body.appendChild(badge);
```

All HTML attributes are lowercase (`badgestyle`, `logocolor`, `labelcolor`, `logowidth`) and reflect directly to camelCase TypeScript properties (`badgeStyle`, `logoColor`, `labelColor`, `logoWidth`). Setting a nullable property to `null` removes the underlying attribute.
