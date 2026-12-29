---
title: Dynamic Badges
description: Query remote JSON, XML, or YAML endpoints using the shieldio-badge-dynamic custom element and ShieldIODynamicBadge class.
---

# Dynamic Badges (`ShieldIODynamicBadge`)

`<shieldio-badge-dynamic>` (`ShieldIODynamicBadge`) renders a live Shields.io badge backed by `https://img.shields.io/badge/dynamic/<datatype>` using a remote JSON, XML, or YAML document.

## Attributes

| HTML attribute | TypeScript property | Required | Description |
| --- | --- | --- | --- |
| `datatype` | `dataType` | Yes | Data format: `json`, `xml`, or `yaml` (`DynamicDataType`) |
| `dataurl` | `dataUrl` | Yes | Public URL of the data document |
| `dataquery` | `dataQuery` | Yes | JSONPath / XPath / YAML query expression |
| `prefix` | `prefix` | No | Text prepended before the queried value |
| `suffix` | `suffix` | No | Text appended after the queried value |

The badge image renders once `datatype`, `dataurl`, and `dataquery` are all populated.

## HTML example

```html
<shieldio-badge-dynamic
  datatype="xml"
  dataurl="https://raw.githubusercontent.com/PH16-Productions/tv.ph16.paperplugin/main/pom.xml"
  label="Java Version"
  dataquery="//*[local-name() = 'java.version']"
></shieldio-badge-dynamic>
```

## TypeScript example

```ts
import { DynamicDataType, ShieldIODynamicBadge } from 'shieldsio-elements';

const badge = document.createElement('shieldio-badge-dynamic') as ShieldIODynamicBadge;
badge.label = 'Version';
badge.dataType = DynamicDataType.JSON;
badge.dataUrl = 'https://example.com/package.json';
badge.dataQuery = '$.version';
badge.prefix = 'v';

document.body.appendChild(badge);
```
