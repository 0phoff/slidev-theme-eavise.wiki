This class creates a CSS flexbox for you to place content in.

> **HINT**  
> The [stack layout](Stack-Layout) is a default layout with this `.stack` class added to the `::content::` slot wrapper.


## Variables
/


## CSS
```css
/* Base Styling */
.stack {
    display: flex;
}

/* Overridable Styling */
:where(.stack) {
    flex-direction: column;
    align-items: center;
    justify-content: center;
}
```