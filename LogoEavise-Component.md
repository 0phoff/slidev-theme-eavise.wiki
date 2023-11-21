This component places the EAVISE logo (icon + text) as an inline svg, which allows you to style it easily.


## Arguments
| Name | Type | Description | Default |
|------|------|-------------|---------|
| color | String | Color of the icon | [kul-blue-600](CSS-Colors) |


## Examples
<details>
<summary>Default</summary>
<table>
<td width='50%'>

![logo_eavise-default](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/5372dd47-ea3c-4f64-a687-98273840e720)

</td>
<td width='50%'>

```md
---
layout: stack
content-class: gap-15
---

# Logo Eavise
::content::

<LogoEavise width="50%" />
<LogoEavise width="50%" color="var(--kul-orange-400)" />

---
```

</td>
</table>
</details>