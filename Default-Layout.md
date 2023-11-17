The default layout is used for most of your slides and -as its name implies- is used whenever you do not specify a layout for your slide.

## Arguments
| Name | Type | Description | Default |
|------|------|-------------|---------|
| color | String | Which color to setup as `slidev-theme-primary` for that slide | [kul-blue-600](CSS-Colors) |
| content-class | String | CSS classes to add to the `::content::` slot wrapper div | 


## Slots
### `::content::`
Roughly speaking, the default layout is constructed as follows:

```vue
<div class="slidev-layout flex flex-col">
  <div class="slot-default">
    <slot />
  </div>
  <div class="slot-content flex-grow">
    <slot name="slot-content" />
  </div>
</div>
```

As you can see it is perfectly valid to place all of your content in the `::default::` slot.
We even provide some default styling for your content in there (first element if it is a title, and some default margin for all others).

However, sometimes you want to be able to center your content vertically or use the remaining space of the slide in a different way.
This is where the `::content::` slot comes in.
By adding a `flex-grow`, the wrapper around the content will effectively grow to take up all remaining space of the slide, allowing you to more easily organize your content.
Because this slot is meant for more advanced placement, it does not provide any default styling of its children whatsoever.

> **HINT**  
> It is fairly straightforward to place your `::content::` by applying some UnoCSS classes through the `content-class` argument.
> In fact, that is exactly how a lot of the other layouts were made (eg. [cluster](Cluster-Layout), [column](Column-Layout), [pile](Pile-Layout), [stack](Stack-Layout)).
> Feel free to use these predefined layouts are construct your own!

### `::footer::`
This slot allows you to add some text in the footer (next to the eavise icon).
By default the text is slightly smaller and colored similarly to the rest of the footer, though it is easily overridable by providing your own styles for `:deep(.slot-footer)`.


## Examples
<details>
<summary>Default</summary>
<table>
<td width='50%'>

![default-default](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/ffb725b6-d6aa-4f1a-885e-cade33bf5924)

</td>
<td width='50%'>

```md
---

# Slide Title
*inline content*  
If you add two spaces after a line it will add a `<br />`.
Tempor culpa minim tempor culpa nisi Lorem ad.

- lists
- are 
- great

---
```

</td>
</table>
</details>

<details>
<summary>Minimal</summary>
<table>
<td width='50%'>

![default-minimal](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/3c0f7beb-939c-464a-87c5-7f7222c06dd6)

</td>
<td width='50%'>

```md
<!-- Set `style: minimal` in the top frontmatter -->

---

# Slide Title
*inline content*  
If you add two spaces after a line it will add a `<br />`.
Tempor culpa minim tempor culpa nisi Lorem ad.

- lists
- are 
- great

---
```

</td>
</table>
</details>

<details>
<summary>Content Slot</summary>
<table>
<td width='50%'>

![default-content](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/b95c1912-e811-48f7-9dfe-559c721fe3d6)

</td>
<td width='50%'>

```md
---
content-class: flex flex-col text-center justify-center
---

# Slide Title
::content::

We center the slot content by using `display: flex`.  
Tempor culpa minim tempor culpa nisi Lorem ad.

---
```

</td>
</table>
</details>

<details>
<summary>Footer Slot</summary>
<table>
<td width='50%'>

![default-footer](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/96f4ee22-509c-4d3c-a539-6468ba21b929)

</td>
<td width='50%'>

```md
---

# Slide Title
*inline content*

::footer::
This is a footer text  
Two lines is probably the maximum that fits well in here...

---
```

</td>
</table>
</details>