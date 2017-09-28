```js

$(window).scroll(function(){
    // detect when we are at the bottom of the page
    // $(window).height(): height of the (browser) window, aka viewport
    // $(document).height(): height of the document being rendererd
    // $(window).scrollTop(): returns the vertical scrollbar position for the selected elements.
    if ($(window).scrollTop() == $(document).height()-$(window).height()){
        alert("We're at the bottom of the page!!");
        
        $.ajax({
          url: "your.html",
          success: function (data) { $('body').append(data); },
          dataType: 'html'
        });
    }
});
```