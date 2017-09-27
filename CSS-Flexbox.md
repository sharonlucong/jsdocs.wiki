- Flexbox
  - provides a more efficient way for layout. 
  - The idea is to give the container the ability to alter its items' width/height to best fill the available space.
  - a flex container expands items to fill available free space, or shrinks them to prevent overflow

- Use

For Container
```css
.container {
  display: flex;
}


.container {
  display: flex;

  flex-direction: row; // direction. row(ltr), row-reverse(rtl), column, column-reverse

  flex-wrap: nowrap; // nowrap(default, all items will be on one line), wrap, wrap-reverse
  
  justify-content: flex-start | flex-end | center |
                   space-between | space-around | space-evenly; 
                   //This defines the alignment along the main axis. 
  
  align-items: flex-start | flex-end | center | baseline | stretch;
               //This defines the default behaviour 
               //for how flex items are laid out along the cross axis on the current line.
  
  align-content: flex-start | flex-end | center | space-between | space-around | stretch;
                // similar to justify-content, for multi-lines
}
```

For Users:
```css
.item {
  order: <integer>; //controls the order in which they appear in the flex container.

  flex-grow: <number>; //default 0, 如果都是1，则大家占据一样space，如果其中一个是2，则这个占据别人的两倍

  algin-self: auto | flex-start | flex-end | center | baseline | stretch;
  //This allows the default alignment (or the one specified by align-items) 
  //to be overridden for individual flex items.
}
```