- CSS files
1. Create a new file in your Bootstrap CSS folder and call it custom.css.
2. Now in the <head> portion of your website, load your new custom CSS file **after** the default bootstrap stylesheet. It should look like this.
```html
<head>
<link rel="stylesheet" type="text/css" href="css/bootstrap.min.css">
<link rel="stylesheet" type="text/css" href="css/custom.css">
</head>
```
3. For example, if you decided that you did not like the rounded corners on the buttons, you could apply the following style in your custom.css file.
```css
.btn {
	border-radius: 0px;
}
```

- Internal StyleSheet

- Inline styling