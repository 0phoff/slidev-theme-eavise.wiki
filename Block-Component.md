The block component allows you to place a colored block with text in it.
Optionally, you can give it a background image as well.


## Arguments
| Name | Type | Description | Default |
|------|------|-------------|---------|
| color | String | Background color | $slidev-theme-primary |
| color-opacity | Number | Opacity of the background color | 0.75 if image else 1 |
| image | String | Background image (can be local file or URL) |
| image-opacity | Number | Opacity of the background image | 1 |
| image-filter | String | [CSS filter](https://developer.mozilla.org/en-US/docs/Web/CSS/filter) for the image |
| image-transform | String | [CSS transform](https://developer.mozilla.org/en-US/docs/Web/CSS/transform) for the image |


## Examples
<details>
<summary>Default</summary>
<table>
<td width='50%'>

![block-default](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/e3a3eaf8-d57c-4119-b330-ab5d325d6dfb)

</td>
<td width='50%'>

```md
---
layout: stack
content-class: gap-8
---

# Block
::content::

<Block>

This is a block.  
Don't forget to have an empty line
between _html-like content_ and **markdown**!

</Block>

<Block
  color="var(--kul-orange-400)"
  class="rounded-4 p-5 text-center"
>

This is another block.  
It has another color and some UnoCSS styling.

</Block>

---
```

</td>
</table>
</details>

<details>
<summary>Image</summary>
<table>
<td width='50%'>

![block-image](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/a7bca462-eda2-42f2-980c-166ab143cd86)

</td>
<td width='50%'>

```md
---
layout: stack
content-class: gap-8
---

# Block
::content::

<Block
  image="https://images.unsplash.com/..."
  image-filter="blur(1px)"
  color="var(--kul-orange-400)"
  color-opacity="0.2"
  class="rounded-3 px-10 py-35"
>

## This Block has an image

</Block>

---
```

</td>
</table>
</details>