The image layout has a fullscreen background image with optionallly a (transparent) overlay color over it.
It is the base class for other layouts as well ([cover](Cover-Layout), [section](Section-Layout)).


## Arguments
| Name | Type | Description | Default |
|------|------|-------------|---------|
| color | String | Background color |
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

![image-default](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/553f30b6-01fb-4391-870c-41a4b908df58)

</td>
<td width='50%'>

```md
---
layout: image
class: stack text-center
image: https://images.unsplash.com/...
---

## You can add content as well.

---
```

</td>
</table>
</details>

<details>
<summary>Color</summary>
<table>
<td width='50%'>

![image-color](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/c8c8a6fa-e673-4454-ab14-a15570842776)

</td>
<td width='50%'>

```md
---
layout: image
class: stack text-center font-800
image: https://images.unsplash.com/...
image-filter: blur(2px)
image-transform: scale(2)
color: var(--kul-orange-400)
color-opacity: 0.5
---

# Be Creative

---
```

</td>
</table>
</details>

<details>
<summary>Gradient</summary>
<table>
<td width='50%'>

![image-gradient](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/96d427c1-8d50-462f-91f2-c18d5b7049b8)

</td>
<td width='50%'>

```md
---
layout: image
class: stack text-center text-black font-600
image: https://images.unsplash.com/...
color: 'linear-gradient(
  45deg,
  #eea2a2 0%,
  #bbc1bf 19%,
  #57c6e1 42%,
  #b49fda 79%,
  #7ac5d8 100%
)'
---

## This wall is white

<style>
    .slidev-layout::after { mix-blend-mode: multiply; }
</style>

---
```

</td>
</table>
</details>