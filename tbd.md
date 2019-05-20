https://www.1point3acres.com/bbs/forum.php?mod=viewthread&tid=525384&extra=page%3D1%26filter%3Dsortid%26sortid%3D311%26searchoption%255B3046%255D%255Bvalue%255D%3D3%26searchoption%255B3046%255D%255Btype%255D%3Dra&ordertype=2&page=1&mobile=2


Search and auto complete
Text justification
Deal hand, show 5 cards from a deck

附一下reduce的代码。。。
function flatten(arr) {  return arr.reduce(function (flat, toFlatten) {    return flat.concat(Array.isArray(toFlatten) ? flatten(toFlatten) : toFlatten);  }, []);}

3. 问题二：图片定位
大叔说，你写个HTML+CSS代码，实现一下这个定位
|-----------|------------|
|              |  image2 |
|              |-----------|
|      image1            |
|                             |
|-----------------------|

我一看就是个绝对定位嘛，两个div一套加上背景图片，外层div relative，内层absolute定到右上角结束了
大叔说那我这图片要是大小不一样怎么办，我说你用JavaScript设置一下，他表示不要用JavaScript。。。于是我再加上两个img


大叔说你这么搞不行啊，image2飞出去了

|------------------------|             |------------|
|                              |             |  image2 |
|                              |             |----------- |
|      image1            |
|                             |
|-----------------------|

. From 1point 3acres bbs
我心想，坏了，难道我又犯低级错误了。。。又看了遍定位代码还是没发现有什么问题。。

大叔看我半天没说话，就问absolute定位是怎么定的，我就说规范上写了四条，在这里适用的是包含块为距离当前块最近的定位值不是static的父元素，因为我设置了外层div的定位值，感觉毫无破绽啊。。。

大叔接着问，块状元素和inline元素的区别是什么，我回答说块状元素生成块级框，前后有断行/行内元素生成行内框，无法设置height和width，大小只能通过line-height, font-size和vertical-align来调

大叔问那image是什么元素，我说是个行内替换元素，跟input很像

大叔问那外层div的width怎么算，我说七个部分加起来，左右margin，左右padding，左右border，子元素width

大叔说不对啊，应该是width fit父元素宽度。我说因为你没设置width和左右边距，这三个值默认都是auto，三个auto的时候，左右边距默认是0，width默认是父元素宽度

其实这一问一答是把我往正确的方向引。。。但是我脑子已经混乱了。。。

大叔说（看你实在是想不出来了）我告诉你答案吧，你没设外层div宽度，也没有collapase宽度，所以你定位是正确的，但是外层div宽度是整个屏幕。。。我瞬间就明白了。。。然后跟他说，外层元素用absolute定位。

大叔问不想绝对定位怎么办，我说可以浮动，浮动元素的width被子元素撑开。他说还可以设置父元素display成inline或者inline-block。。。

然后又问了下点击事件的处理，冒泡和捕获的区别，怎么停止事件传播之类的，然后就结束了。。。
--------------------------------------------------------------------------------------------------------

