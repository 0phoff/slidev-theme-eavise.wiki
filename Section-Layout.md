The section layout can be used to break your presentation into multiple parts.
Internally, it is using the [image layout](Image-Layout) and thus can utilize all of its arguments.


## Arguments
| Name | Type | Description | Default |
|------|------|-------------|---------|
| number | Number | Section number | 
| color | String | Background color | `default` $slidev-theme-primary │ `minimal` undefined |
| color-opacity | Number | Opacity of the background color | 0.75 if image else 1 |
| image | String | Background image (can be local file or URL) |
| image-opacity | Number | Opacity of the background image | 1 |
| image-filter | String | [CSS filter](https://developer.mozilla.org/en-US/docs/Web/CSS/filter) for the image |
| image-transform | String | [CSS transform](https://developer.mozilla.org/en-US/docs/Web/CSS/transform) for the image |

## Slots
/


## Examples
<details>
<summary>Default</summary>
<table>
<td width='50%'>

![section-default](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/bef6b58e-26e3-480f-b53d-d504f9340441)

</td>
<td width='50%'>

```md
---
layout: section
---

# Section Title

---
```

</td>
</table>
</details>

<details>
<summary>Minimal</summary>
<table>
<td width='50%'>

![section-minimal](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/76139503-5ef4-4268-bb41-b910e2d29736)

</td>
<td width='50%'>

```md
<!-- Set `style: minimal` in the top frontmatter -->

---
layout: section
---

# Section Title

---
```

</td>
</table>
</details>

<details>
<summary>Numbered</summary>
<table>
<td width='50%'>

![section-number](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/3c676d39-88b9-4678-9a5d-6c6b086068b4)

</td>
<td width='50%'>

```md
---
layout: section
number: 1
image: https://images.unsplash.com/...
---

# Section Title

---
```

</td>
</table>
</details>

<details>
<summary>Numbered Minimal</summary>
<table>
<td width='50%'>

![section-minimal-number](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/a5734d32-a025-47bb-b7e6-93fc3bc585c5)

</td>
<td width='50%'>

```md
<!-- Set `style: minimal` in the top frontmatter -->

---
layout: section
number: 8
---

# Section Title

---
```

</td>
</table>
</details>