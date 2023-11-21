This component places the KU Leuven + EAVISE logo as an inline svg, which allows you to style it easily.



## Arguments
| Name | Type | Description | Default |
|------|------|-------------|---------|
| color | String | Color of the icon | Multicolored base logo |


## Examples
<details>
<summary>Default</summary>
<table>
<td width='50%'>

![logo_eavise_kul-default](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/58d0a930-c00f-4641-9c94-d4040aa88197)

</td>
<td width='50%'>

```md
---
layout: stack
content-class: gap-15
---

# Logo Eavise KUL
::content::

<LogoEaviseKUL width="50%" />
<LogoEaviseKUL width="50%" color="var(--kul-orange-400)" />

---
```

</td>
</table>
</details>