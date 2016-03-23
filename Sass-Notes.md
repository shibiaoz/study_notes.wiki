# Sass Notes

1. 变量
变量规则与less类似，less 用@来声明，sass 用$来声明
***

2. 嵌套
嵌套规则与less一致
***

3. 导入@import ‘文件名’ 与less 一样 
***

4. mixin 
sass mixin 
声明语法@mixin name-for-mixin ($p1,$p2){}
使用语法，body{@include 空格 name-for-mixin(p1,p2)}
less mixin
声明语法
.name-for-mixin($p1,$p2){}
使用语法body{.name-for-mixin(p1,p2)}

Refrence
- [Sass guide](http://www.w3cplus.com/sassguide/)