The cluster layout is a [default](Default-Layout) variant with the [cluster](Cluster-Class) class applied to its `::content::` slot.
It places the `::content::` in an MxN grid.


## Arguments
| Name | Type | Description | Default |
|------|------|-------------|---------|
| color | String | Which color to setup as `slidev-theme-primary` for that slide | [kul-blue-600](CSS-Colors) |
| content-class | String | CSS classes to add to the `::content::` slot wrapper div |
| columns | Number | Number of columns to create | 1 |
| rows | Number | Number of rows to create | automatically computed |

## Slots
### `::content::`
The elements inside of the content slot get placed in a CSS grid.
Check out our [slots guide](Slots) for more information about the inner workings of this slot.

> **HINT**  
> You can easily override the basic [cluster styles](Cluster-Class) by providing UnoCSS classes to the `content-class` argument.

### `::footer::`
This slot allows you to add some text in the footer (next to the eavise icon).
By default the text is slightly smaller and colored similarly to the rest of the footer, though it is easily overridable by providing your own styles for `:deep(.slot-footer)`.


## Examples
<details>
<summary>Default</summary>
<table>
<td width='50%'>

![cluster-default](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/09913df8-3bf5-45f1-b3dc-cb791dcdb328)

</td>
<td width='50%'>

```md
---
layout: cluster
columns: 3
content-class: text-center
---

# Slide Title
::content::

This layout constructs an NxM grid.

The `columns` argument should be set in most cases.

The `rows` argument will be computed automatically. 

paragraph 4

paragraph 5

---
```

</td>
</table>
</details>

<details>
<summary>Specific Rows</summary>
<table>
<td width='50%'>

![cluster-rows](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/1dcfb1c8-9e56-439f-a886-f25a042a445b)

</td>
<td width='50%'>

```md
---
layout: cluster
columns: 3
rows: 3
content-class: text-center
---

# Slide Title
::content::

You can optionally specify the number of rows, so that even empty rows get created.

paragraph 2

paragraph 3

paragraph 4

---
```

</td>
</table>
</details>

<details>
<summary>Column & Row Placement</summary>
<table>
<td width='50%'>

![cluster-placement](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/bf559624-2324-47eb-befe-7e0b3ab9c6da)

</td>
<td width='50%'>

```md
---
layout: cluster
columns: 3
rows: 2
content-class: text-center p-14 gap-5
---

# Slide Title
::content::

<Block class="w-full h-full stack col-start-2">

You can place items in the grid
with `col-start-X` and `row-start-X`

</Block>

<Block class="w-full h-full stack row-span-2">

`row-span-X` and `col-span-X` can be used
to have elements that cover multiple rows or columns

</Block>

<Block class="w-full h-full stack col-span-2">

This block has `col-span-2`
and is placed in the last possible position

</Block>

---
```

</td>
</table>
</details>