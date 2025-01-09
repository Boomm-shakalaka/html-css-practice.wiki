# HTML

# 概念

- HTML：网页元素的结构
- CSS：网页的外观样式
- JavaScript：网页交互

# HTML基本结构

- <html>：根标签
- <head>：文件头部，必须设置title
- <title>：网页标题
- <body>：网页内容

```html
<DOCTYPE html> <!--声明是html5版本-->
<html lang= "zh">
<head>
	<meta charset="UTF-8"/>  <!--万国码，统一使用'UTF-8'-->
	<title></title>
</head>
<body>
</body>
```

# HTML常用标签

## 标题标签

```html
<h1> 一级标签，作为标题使用 </h1>
<h6>总共有六级 </h6>
```

## 段落标签

```html
<p> 第一段 </p>
<p> 第二段 </p>
```

## 换行标签

```html
<br />
```

## 文本格式化标签

```html
<strong>这是一个加租标签</strong> 
<b>这是一个加租标签</b> 
<em>这是一个斜体标签</em>
<i>这是一个斜体标签</i>
<ins>这是一个下划线标签</ins> 
<u>这是一个下划线标签</u> 
<del>这是一个删除线标签</del>
<s>这是一个删除线标签</s>
```

## <div>和<span>标签

- 没有语义，一个盒子来装内容
- <div>：用来布局，一行只能放一个div
- <span>：用来布局，一行可以有多个span，一定间距隔离

## 图像标签

```html
<img src="test1.jpg" alt="图片加载失败替换显示的文本" title="鼠标放到图像上的提示文本" width="200px" height="200px"\>
```

## 超链接标签

- anchor：锚
- _self是当前窗口*，_*blank是打开新窗口

```html
<a href="URL" target="目标窗口弹出方式，默认为_self">这是一个超链接</a>
<a href="#" >这是一个空链接</a>
<a href="img.zip" >这是一个本地下载链接</a>
<a href="URL"><img src="PATH"/>网页元素链接</a>
```

### 锚点链接

快速定位到页面中的某个位置

```html
<h3 id="two">第二季介绍</h3>
<a href="#two">第二季</a>
```

## 注释标签

```html
<!--注释标签 快捷键 (ctrl + /) -->
```

## 特殊字符

![image.png](notion/img/特殊字符.png)

# HTML表格

## 基本语法

1. <th></th>：table head，表头
2. <tr></tr>：行
3. <td></td>：table data，单元格内容

```html
<table>
    <tr>
        <th>名字</th> 
        <th>学号</th>
        <th>性别</th>
        <th>年龄</th>
    </tr>
    <tr>
        <td>张三</td> 
        <td>1001</td>
        <td>男</td><td>20</td>
    </tr>
    <tr>
        <td>李四</td> 
        <td>1002</td>
        <td>女</td>
        <td>21</td>
    </tr>
    <tr>
        <td>王五</td> 
        <td>1003</td>
        <td>男</td>
        <td>22</td>
    </tr>
</table>
```

## 表格结构标签

分成表格头部和主体两大部分

1. <thead>：头部区域
2. <tbody>：主体区域

```html
<table>
	<thead>
    <tr>
        <th>名字</th> 
        <th>学号</th>
        <th>性别</th>
        <th>年龄</th>
    </tr>
   </thead>
   <tbody>
    <tr>
        <td>张三</td> 
        <td>1001</td>
        <td>男</td><td>20</td>
    </tr>
    <tr>
        <td>李四</td> 
        <td>1002</td>
        <td>女</td>
        <td>21</td>
    </tr>
    <tr>
        <td>王五</td> 
        <td>1003</td>
        <td>男</td>
        <td>22</td>
    </tr>
   </tbody>
</table>
```

## 合并单元格

1. 跨行合并：rowspan=”合并个数”
2. 跨列合并：colspan=”合并个数”

```html
<td colspan="2"></td>
```

# HTML列表

- 用于布局，整齐、整洁
- 无序列表、有序列表和自定义列表

## 无序列表

- <ul>表示无序列表，<li>定义标签内容

```html
<ul>
	<li>第一项</li>
	<li>第二项</li>
	<li>第三项</li>
</ul>
```

## 自定义列表

- 没有任何符号

```html
<dl>
	<dt>关注我们</dt>
	<dd>新浪微博</dd>
	<dd>微信</dd>
	<dd>电话</dd>
</dl>
	
```

## 有序列表

- <ol>，数字排序，<li>定义标签内容

```html
<ol>
	<li>第一项</li>
	<li>第二项</li>
	<li>第三项</li>
</ol>
```

# HTML表单

搜集信息

```html
<form action="URL地址" method="get/post" name="名称">
<!--各种元素-->
</form>
```

## <input>输入元素

```html
用户名: <input type="text" name="username" value="默认值" />
密码：<input type="password" name="pwd" />
<!--单选按钮和复选框要同一个name-->
性别：男<input type="radio" name="gender" checked="checked" /> 女<input type="radio" name="gender" />
<!--表单提交按钮-->
<input type="submit" value="注册">
<!--表单重置按钮-->
<input type="reset" value="重置">
<!--表单按钮-->
<input type="button" value="按钮">
```

## <label>元素

绑定表单元素，当点击<label>中的文本，会自动对应到表单元素

```html
    <form>
        <label for="text">用户名：</label>
        <input type="text" id="text"><br/>
        <input type="radio" name="gender" id="gender-male" />
        <label for="gender-male">男</label>
        <input  type="radio" name="gender" id="gender-female" />
        <label for="gender-female">女</label>
    </form>
```

## <select>下拉表单

```html
<select>
	<option>选项一</option>
	<option selected="selected">选项二</option>
</select>
```

## <textarea>文本域

```html
<textarea rows="3" cols="20">
</textarea>
```

# 练习题

<aside>
💡

01-html注册页面.html

</aside>