This page contains a variety of CSS tips and tricks that can be useful for creating your slides.


## Scoped Styles
The easiest way to style you slides is to add a `<style />` tag in your markdown file.
These style tags are scoped by default, which means that you can simply use `div`, `h1`, `span`, etc. as selectors and it will only apply to your current style.

Read more about scoped styles [here](https://sli.dev/guide/syntax.html#embedded-styles)

> **HINT**  
> While you can technically place as many `<style />` tags as you want, we recommend you to only have one style tag per slide and always have it as the last element of your slide.


## UnoCSS
Instead of manually styling your elements, it is often faster and more readable to use UnoCSS classes.
The idea behind UnoCSS is to have an atomic class for each behavior (css statement) you want to change.
While it can be daunting to learn all of these classes by heart, you will quickly notice you keep using the same ones over and over.

UnoCSS provides an [interactive documentation page](https://unocss.dev/interactive/), where you can search classes or css statements you want to apply.
However, in order to have the same classes as is configured in slidev and in this theme, we recommend you to click on the config (cogwheel icon) and paste the following configuration.
Note that you usually only need to enter this configuration once, as it is saved on your computer.

<details>
<summary>UnoCSS Configuration</summary>

```js
import { defineUnoSetup } from '@slidev/types'
import {
    presetAttributify,
    presetIcons,
    presetUno,
    transformerDirectives,
    transformerVariantGroup,
  } from 'unocss'

export default defineUnoSetup(() => ({
    safelist: [
      '!opacity-0',
    ],
    shortcuts: {
    },
    variants: [
      // Initial: provide default styling that is easily overridable
      (matcher) => {
        if (!matcher.startsWith('initial:'))
            return matcher
        return {
          matcher: matcher.slice(8),
          selector: s => `html :where(${s})`,
        }
      }
    ],
    rules: [
      // Text Font size
      [/^text-base$/, () => ({'font-size': '1em', 'line-height': 1.4})],
      [/^text-(\d+)s$/, ([, value]) => {
        const parsedNum = Number(value);
        const fontSize = `${Math.max(1 - (parsedNum * 0.125), 0.125)}em`;
        const lineHeight = 1.4;
        return {'font-size': fontSize, 'line-height': lineHeight};
      }],
      [/^text-(\d+)l$/, ([, value]) => {
        const parsedNum = Number(value);
        const fontSize = `${1 + (parsedNum * 0.125)}em`;
        const lineHeight = parsedNum <= 3 ? 1.4 : (parsedNum <= 6 ? 1.2 : (parsedNum <= 9 ? 1.1 : 1));
        return {'font-size': fontSize, 'line-height': lineHeight};
      }],
    ],
    presets: [
      presetUno(),
      presetAttributify(),
      presetIcons(),
    ],
    transformers: [
      transformerDirectives({ enforce: 'pre' }),
      transformerVariantGroup(),
    ],
}))
```

</details>

> **HINT**  
> UnoCSS is also available inside of your `<style />` tags by using `@apply <classname>`.
> It also allows you to nest selectors if you want to.

## Flex and Grid
Placing your content where you want to can be quite tedious if you are not very well acquainted with (modern) HTML and CSS.
While having a complete understanding of all the newest CSS concepts is not necessary and probably not feasible for most users of this theme, it might be beneficial to learn about two concepts named `flexbox` and `grid`.

- [Flexbox tutorial](https://www.youtube.com/watch?v=u044iM9xsWU)
- [Flexbox cheatsheet](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)  
- [Grid tutorial](https://www.youtube.com/watch?v=rg7Fvvl3taU)
- [Grid cheatsheet](https://css-tricks.com/snippets/css/complete-guide-grid/)


## Predefined Classes
Most of the layouts provided by this theme were created with a single CSS class with the same name as the layout.  
You can often reuse these classes in (sub-)parts of your own layouts instead of rewriting them with UnoCSS classes or manual styling.

You can find more information about these classes in this wiki by looking under the CSS heading in the sidebar!