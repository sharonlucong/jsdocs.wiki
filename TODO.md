- [x] css preprocessor benefits pros,cons
- [ ] why you want to prevent event bubbling, event delegation.
- [ ] difference between prototype inheritance and classical inheritance
- [x] search in rotated/sorted array
- [x] isomorphic string
- [ ] http://www.linkedin.com?q1=v1&q2=v2
写一个函数提取query string，返回. 1point 3acres 璁哄潧
{q1: 'v1', q2: 'v2'}
有点坑，需要考虑没query string，或者有fragement的情况http://www.linkedin.com?q1=v1&q2=v2#xxx
这样子的话就要写regular expression进行处理

写个function 来 parse query string. 先让你写个带query string的url. 
http://example.com/over/there?name=ferret&id=1  parse完后生成一个object 
应该是 {name: ["ferret", "tom"], id: "1"}
followup 1: http://example.com/over/there?name=ferret&name=tom&id=1 parse完后生成一个object {name: [", id: "1"}
followup 2: 如果url是encode,要先decode 
- [ ] 
Lowest Common Ancestor


Asynchronously iterate through a list (要用到promise，务必把promise的知识复习一下)

- [ ] 写一个类似于点赞功能的ui，点赞之后旁边的数字+1，取消之后-1
写html的时候问了怎么改进accessiblity和symentic？用了一些<header><footer>之类的标签，加了role属性。
写了个js函数来处理button toggle，事件绑定在外层容器上用了事件代理来处理点击操作
- [ ] Object Comparison https://stackoverflow.com/questions/1068834/object-comparison-in-javascript
- [ ]  roman numeral to number
- [ ] find the missing braces in a string of code 

- [ ] First round was general frontend questions, was asked to created a custom tooltip component, like the one in linked in homepage. whiteboared everything from markup to css to javascript.

在主页上有很多人的名字（anchor tags），要求写出anchor（html，就是<a />），以及如果hover上anchor之后显示popup（里面有个人资料具体信息）的js代码，可用Library。（不用写CSS）
注意点：同一个名字可能出现多次，JS要写cache，而且得cache promise object

给了一个图的链接，其实就是用html写个form，然后简单问了一下如何分成两列，最后写个Ajax，可以用第三方library。
Reverse double linked list  
Write an implementation of jQuery's addClass() in vanilla JS (with a few added requirements)  
people you may know 的mark up
Given a staircase, you can jump 1, or 2, or 3 steps each time, how many ways you can jump to N level staircase  
difference between prototype inheritance and classical inheritance
css preprocessor benefits pros,cons
why you want to prevent event bubbling, event delegation.

万万没想到上来就让我实现 一个popup 其实很简单
但是最后让给button 加 click功能的时候 不好
问了document.getElementByClassName("name") 返回的是什么  
怎么加 click在 这些button上 哎 基础不好是硬伤

given a tree structrue {'s1':'([])','s2:{s3:'{[(]}'}','s4':''}, 判断这个given tree是否是valid tree（即里面的元素都是valid parentheses）
dom  操作
transform: translate(-50%, -50%);
- [ ] people you may know (infinite scroll?) 
- [ ] flex