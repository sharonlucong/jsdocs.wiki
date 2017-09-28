### Float
- *Definition*: **float** is a CSS positioning property. Floated elements remain a part of the flow of the web page (different than absolute positioning).
- *Values*: `left`, `right`, `none`, `inherit`
- *Used for*:
  - wrap text around images
  - create layouts
- *Advantages*: changing size of floated elements will cause reflow of the page. (won't need to worry about overlapping issue)

### Clearing Float
Any element that has the `clear` property set will not move up adjacent to the float. but will move itself down.

#### `clear`
- *Values*: `left`, `right`, `both`, `none` (`left` and `right` can be used to only clear the float from one direction)

#### Collapse issue with float
If a parent element contains nothing but floated elements, the height of it would literally collapse to nothing.
- Case 1: Insert an empty div
```html
<div class="container">
  <div class="el-1">I'm floated...</div>
  <div class="el-2">I'm also floated...</div>
  <div style="clear:both;"></div>
</div>
```

- Case 2: The Overflow Method
Setting the `overflow` to `auto` or `hidden` on parent element, thus the parent will expand to contain the floats.
```html
.container {
  overflow: hidden;
}
<div class="container">
  <div class="el-1">I'm floated...</div>
  <div class="el-2">I'm also floated...</div>
</div>
```

- Case 3: Use a CSS pseudo selector to clear, apply a class `clearfix` to the parent
```html
.clearfix:after {
   content: "."; 
   visibility: hidden; 
   display: block; 
   //height: 0; 
   clear: both;
}
```
