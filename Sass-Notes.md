# Sass Notes

1. 变量
> 变量规则与less类似，less 用@来声明，sass 用$来声明

2. 嵌套
> 嵌套规则与less一致


3. 导入@import ‘文件名’ 与less 一样 

4. mixin 
> sass mixin 
声明语法@mixin name-for-mixin ($p1,$p2){}
使用语法，body{@include 空格 name-for-mixin(p1,p2)}
less mixin
声明语法
.name-for-mixin($p1,$p2){}
使用语法body{.name-for-mixin(p1,p2)}

5. 扩展/继承
> sass可通过@extend来实现代码组合声明

`这种方式虽然让代码写起来很简洁，但是整体来说不是很直观，需要约定命名规则，避免一个改变基类导致其他地方出问题`
```
//sass style
//-----------------------------------
.message {
  border: 1px solid #ccc;
  padding: 10px;
  color: #333;
}

.success {
  @extend .message;
  border-color: green;
}

.error {
  @extend .message;
  border-color: red;
}

.warning {
  @extend .message;
  border-color: yellow;
}
```
output=>
```
//css style
//-----------------------------------
.message, .success, .error, .warning {
  border: 1px solid #cccccc;
  padding: 10px;
  color: #333;
}

.success {
  border-color: green;
}

.error {
  border-color: red;
}

.warning {
  border-color: yellow;
}
```

Refrence
- [Sass guide](http://www.w3cplus.com/sassguide/)