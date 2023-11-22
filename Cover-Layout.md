The cover layout is used as the first slide of your presentation.
As such it usually contains your presentation title (+subtitle), author names, date, logos, etc.
Internally, it is using the [image layout](Image-Layout) and thus can utilize all of its arguments.


## Arguments
| Name | Type | Description | Default |
|------|------|-------------|---------|
| author | String | Name of the author(s) of the presentation |
| date | String | Date of the presentation | XX Month YYYY (current date) |
| logo-color | String | Color of the Eavise logo (set to undefined to have the default colors) | `default` white │ `minimal` undefined |
| color | String | Background color | `default` $slidev-theme-primary │ `minimal` undefined |
| color-opacity | Number | Opacity of the background color | 0.75 if image else 1 |
| image | String | Background image (can be local file or URL) |
| image-opacity | Number | Opacity of the background image | 1 |
| image-filter | String | [CSS filter](https://developer.mozilla.org/en-US/docs/Web/CSS/filter) for the image |
| image-transform | String | [CSS transform](https://developer.mozilla.org/en-US/docs/Web/CSS/transform) for the image |


## Slots
### `::logo::`
You can use this slot to add extra logos next to the eavise one.
You should add them as `<img />` tags and not markdown as the wrapping paragraph otherwise messes with the layout.

> **NOTE**  
> By default the logos are placed in a `flex` container, which allows the logos to shrink to fit into the provided place.
> Because we do not know what type of logos a user might add (different aspect ratios), we did not enable `flex-grow` to make the logos grow to fill all available space.
> If a logo looks very small, you can either put an explicit width in the image tag (eg. `width="400"`), or enable enable flex-grow with a style tag (eg. `:deep(.logo img) { flex-grow: 1 !important; }`)


## Examples

<details>
<summary>Default</summary>
<table>
<td width='50%'>

![cover-default](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/86166282-056e-4f5e-9bad-42fd435a940c)

</td>
<td width='50%'>

```md
---
theme: eavise
author: John Doe
---

# Presentation Title
## Subtitle

---
```

</td>
</table>
</details>

<details>
<summary>Image</summary>
<table>
<td width='50%'>

![cover-image](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/457544f3-9836-4ed1-9548-c3c9c35ac9ed)


</td>
<td width='50%'>

```md
---
theme: eavise

author: John Doe
image: https://images.unsplash.com/...
image-filter: blur(2px) grayscale(0.5)
---

# Presentation Title
## Subtitle

---
```

</td>
</table>
</details>

<details>
<summary>Minimal</summary>
<table>
<td width='50%'>

![cover-minimal](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/6fed3bdd-fbe5-45f6-ae07-340b042460a2)

</td>
<td width='50%'>

```md
---
theme: eavise
style: minimal

author: John Doe
---

# Presentation Title
## Subtitle

---
```

</td>
</table>
</details>

<details>
<summary>Gradient</summary>
<table>
<td width='50%'>

![cover-gradient](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/1b3a0916-ea36-4daf-99ab-b3eb6050d0bc)

</td>
<td width='50%'>

```md
---
theme: eavise

author: John Doe
image: https://images.unsplash.com/...
image-filter: grayscale(0.5)
color: linear-gradient(180deg, rgba(0,0,0,0) 0%, rgba(0,0,0,0.9) 85%)
color-opacity: 1
logo-color: undefined
---

# Presentation Title
## Subtitle

---
```

</td>
</table>
</details>

<details>
<summary>Logo</summary>
<table>
<td width='50%'>

![cover-logo](https://github.com/0phoff/slidev-theme-eavise/assets/11853089/d0354062-c2e6-44b6-872c-2361e4b00055)

</td>
<td width='50%'>

```md
---
theme: eavise
style: minimal

author: John Doe
class: text-left
---

# Presentation Title
## Subtitle

::logo::
<img alt="logo1" src="https://img.logoipsum.com/241.svg" />
<img alt="logo2" src="https://img.logoipsum.com/211.svg" />

---
```

</td>
</table>
</details>