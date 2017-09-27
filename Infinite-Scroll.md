```js

$(window).scroll(function(){
    // detect when we are at the bottom of the page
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