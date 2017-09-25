### What are CSS pre-processors
Pre-processors extend CSS with `variables`, `operators`, `functions`, `mixins` and many more other usable assets. **SASS**, **LESS** and **Stylus** are the well known ones. 

### Why CSS pre-processors
CSS is primitive and incomplete. Building a function, reusing a definition or inheritance are hard to achieve. 
- Nested syntax
  - CSS lacks visual hierarchy while working with child selectors, pre-processors increases the readbility
```css
//sass
ul {
    margin: 0;

    li {
        float: left;
    }

    a {
        color: $link-color;

        &:hover {
            color: $link-hover;
        }
    }
}

//stylus
link-color = #999
link-hover = #229ed3

ul
  margin 0
    li
      float left
    a
      color link-color
      &:hover
        color link-hover
```
- Ability to define variables
  - e.g. Instead of writing color individually, we could define colors and use them all over CSS files
```css
// Sass
$font-size: 16px;
div {
  font-size: $font-size;
}

//Stylus
font-size = 16px
div
  font-size font-size
```

- Ability to define mixins
  - Mixins are kind of like functions
```css
// sass
@mixin bordered($width) {
    border: $width solid #ddd;

    &:hover {
        border-color: #999;
    }
}

h1 {
    @include bordered(5px);
}

//stylus
bordered(w)
  border: n solid #ddd
  &:hover
    border-color: #999

h1
  bordered(5px)
```

- Extends: useful for sharing a generic styling
```css
//stylus
.block
  margin 10px 5px

p
  @extend .block
  border 1px solid #eee

ul
ol
  @extend .block
  color #333
  text-transform uppercase
```

- if/else statements
```css
// stylus
// lightness(color) is a color operation

if lightness(color) > 30%
    background-color black
else
    background-color white
```

- Loops, Math
```css
//stylus
for num in (1..3)
  .border-{num}
     border 1px * num solid blue
```

- Imports: rather than using a one large file, we can separate our codes in small pieces.
```css
//stylus

@import "library"
@import "mixins/mixin.styl"
@import "reset.css
```

### Cons for CSS pre-processors
- file size would be big because of the nesting
- more process and consumes more time: need to compile files to .css files.
- debugging is harder: css line numbers are irrelevant for original files