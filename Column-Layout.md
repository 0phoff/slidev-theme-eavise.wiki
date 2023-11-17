The column layout is a [default](Default-Layout) variant with the [column](Column-Class) class applied to its `::content::` slot.
Every direct child of the `::content::` slot is placed in its own column.


## Arguments
| Name | Type | Description | Default |
|------|------|-------------|---------|
| color | String | Which color to setup as `slidev-theme-primary` for that slide | [kul-blue-600](CSS-Colors) |
| content-class | String | CSS classes to add to the `::content::` slot wrapper div |


## Slots
### `::content::`
The elements inside of the content slot get placed as (equal) columns with a grid.
Check out our [slots guide](Slots) for more information about the inner workings of this slot.

> **HINT**  
> You can easily override the basic [column styles](Column-Class) by providing UnoCSS classes to the `content-class` argument.

### `::footer::`
This slot allows you to add some text in the footer (next to the eavise icon).
By default the text is slightly smaller and colored similarly to the rest of the footer, though it is easily overridable by providing your own styles for `:deep(.slot-footer)`.


## Examples
<details>
<summary>Default</summary>
<table>
<td width='50%'>

![column-default](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/8d6ad1c2-c953-4a95-94b5-eb33642250d2)

</td>
<td width='50%'>

```md
---
layout: column
---

# Slide Title
::content::

<div class="bg-$kul-blue-200 text-white w-full text-center">
Every child is a separate column.
</div>

<LogoEavise />

---
```

</td>
</table>
</details>

<details>
<summary>Column Span</summary>
<table>
<td width='50%'>

![column-span](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/10bdcccb-949c-4959-be03-a1685c90906a)

</td>
<td width='50%'>

```md
---
layout: column
content-class: text-center px-5
---

# Slide Title
::content::

This layout places each child element in a separate column.

By default, all columns have the same width.

You can make an element wider by applying the `col-span-x` class.

<style>
p:last-child { @apply col-span-2; }
</style>

---
```

</td>
</table>
</details>