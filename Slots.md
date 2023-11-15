[Slots](https://vuejs.org/guide/components/slots.html) are a powerful concept in Vue that allows you to place HTML content in different spots of a vue component.

<table>
<tr>
<td><b>Component</b></td>
<td><b>Usage</b></td>
<td><b>Result</b></td>
</tr>
<tr>
<td>

```vue
<template>
  <header>
    <slot name="header" />
  </header>
  <main>
    <slot />
  </main>
  <footer>
    <slot name="footer" />
  </footer>
</template>
                                  
                                  
```

</td>
<td>

```vue
<Component>
  <template #header>
    <h1>My Website</h1>
  </template>
  
  <template #default>
    <div>content</div>
  </template>

  <template #footer>
    <div>john.doe@webdev.com</div>
  </template>
</Component>
```

</td>
<td>

```vue
<header>
  <h1>My Website</h1>
</header>
<main>
  <div>content</div>
</main>
<footer>
  <div>john.doe@webdev.com</div>
</footer>
                                  
                                  
                                  
                                  
```

</td>
</tr>
</table>