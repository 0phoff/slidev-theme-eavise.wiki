The Stack layout is a [default](Default-Layout) variant with the [stack](Stack-Class) class applied to its `::content::` slot.

Compared to the [column](Column-Layout) and [row](Row-Layout) layouts, this layout uses a flexbox instead of grid.
This means the size of the rows/columns are defined by the size of the children instead of being equally distributed.

## Arguments
| Name | Type | Description | Default |
|------|------|-------------|---------|
| color | String | Which color to setup as `slidev-theme-primary` for that slide | [kul-blue-600](CSS-Colors) |
| content-class | String | CSS classes to add to the `::content::` slot wrapper div | 


## Slots
### `::content::`
The elements inside of the content slot get placed in the white area of the slide with a flexbox.
Check out our [slots guide](Slots) for more information about the inner workings of this slot.

> **HINT**  
> You can easily override the basic [stack styles](Stack-Class) by providing UnoCSS classes to the `content-class` argument.

### `::footer::`
This slot allows you to add some text in the footer (next to the eavise icon).
By default the text is slightly smaller and colored similarly to the rest of the footer, though it is easily overridable by providing your own styles for `:deep(.slot-footer)`.


## Examples
<details>
<summary>Default</summary>
<table>
<td width='50%'>

![stack-default](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/94d79a69-da73-4480-a3d3-cd9ab7aab7cc)

</td>
<td width='50%'>

```md
---
layout: stack
---

# Slide Title
::content::

Each element of the content slot gets stacked with a flexbox.

1. ABC
2. DEF

By default the content is centered on the page.

---
```

</td>
</table>
</details>

<details>
<summary>Minimal</summary>
<table>
<td width='50%'>

![stack-minimal](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/083c3e1b-007f-4ffe-9362-47b1069f9fe1)

</td>
<td width='50%'>

```md
<!-- Set `style: minimal` in the top frontmatter -->

---
layout: stack
---

# Slide Title
::content::

Each element of the content slot gets stacked with a flexbox.

1. ABC
2. DEF

By default the content is centered on the page.

---
```

</td>
</table>
</details>

<details>
<summary>Justify Start</summary>
<table>
<td width='50%'>

![stack-justify-start](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/a5bfa5d4-bc6b-4a66-b6dd-2f084992f73c)

</td>
<td width='50%'>

```md
---
layout: stack
content-class: justify-start gap-8
---

# Slide Title
::content::

Each element of the content slot gets stacked with a flexbox.

1. ABC
2. DEF

We put the content at the top and added a gap between each element.

---
```

</td>
</table>
</details>

<details>
<summary>Justify Between</summary>
<table>
<td width='50%'>

![stack-justify-between](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/9966da36-b10b-471d-9044-eb32c2c72cef)

</td>
<td width='50%'>

```md
---
layout: stack
content-class: justify-between py-15
---

# Slide Title
::content::

Each element of the content slot gets stacked with a flexbox.

1. ABC
2. DEF

We added vertical padding and spread out the elements in the remaining space.

---
```

</td>
</table>
</details>

<details>
<summary>Flexible Columns</summary>
<table>
<td width='50%'>

![stack-columns](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/fe5f5046-303b-406c-9749-81016efbac68)

</td>
<td width='50%'>

```md
---
layout: stack
content-class: flex-row px-15 gap-10
---

# Slide Title
::content::

Each element of the content slot gets stacked with a flexbox.

We changed the orientation and added horizontal padding and a gap between the elements.

---
```

</td>
</table>
</details>