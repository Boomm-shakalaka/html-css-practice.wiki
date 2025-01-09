# CSS

# CSS语法规范

![image.png](notion/img/CSS语法规范.png)

```html
<head>
	<style>
		/*选择器{样式} */
		p{ 
			color: red;
			font-size: 25px;
		}
	</style>
<head>
```

# CSS基础选择器

![image.png](notion/img/CSS基础选择器.png)

## 标签选择器

```css
标签名{
	属性1：属性值1;
}
p {
		color: red;
	}

```

## 类选择器

调用class，可重复调用

```css
. 类名{
	属性1：属性值1;
}
```

### 多类名选择器

把公共样式放到一个类里面

```html
<style>
	.box {
		width: 100px;
		height: 100px;
	}
	.red{
		background-color: red;
	}
	.green{
		background-color: green;
	}
</style>
<body>
		<!--多类名-->
		<div class='box red'>红色</div>
		<div class='box green'>绿色</div>
</body>
```

## id选择器

调用id，不可重复调用

```css
# id名{
	属性1：属性值1;
}
```

```html
<style>
	.box {
		width: 100px;
		height: 100px;
	}
	#red{
		background-color: red;
	}
	#green{
		background-color: green;
	}
</style>
<body>
		<!--多类名-->
		<div class='box' id='red'>红色</div>
		<div class='box' id='green'>绿色</div>
</body>
```

## 通配符选择器

使用’*’定义，表示选取页面中的所有元素

```css
* {
	属性1：属性值1;
}
```

# CSS字体属性

- font-family: 'Times New Roman', Times,'宋体';
- font-size: 20px;
- font-weight: bold; /font-weight: 700;    —字体加粗
- font-style: normal/italic

## 字体复合属性

- 直接一行输出
- 顺序不能变, font-size和font-family一定得有

```css
div{
	/* font: font-style font-weight font-size font-family; */
	font: italic 700 16px '宋体';
}
```

# CSS文本属性

### 文本颜色

- color: red / rgb(255,255,255) / rgb(100%,0,0);

### 对齐文本

- text-align: center/left/right;

### 装饰文本

- text-decoration: none/underline/overline/line-through

### 文本缩进

- 首行缩进：text-indent: 10px/2em;
    
    <aside>
    💡
    
    em是一个相对单位，当前元素(font-size)一个文字的大小
    
    </aside>
    

### 行间距

- line-height: 10px;

# CSS引入方式

## CSS样式表

### 内嵌样式表

- 写在html页面<head>的<style>里面

### 行内样式表

- 写在html中的<body>的标签内部

### 外部样式表

- 单独文件
    
    ```html
    <head>
    	<link rel='stylesheet' href='.css'>
    </head>
    ```
    

# CSS Emmet语法

使用缩写提高编写速度

## 快速生成HTML结构语法

- +tab生成
- 快速生成标签：div +tab
- 生成多个相同标签：div*3 +tab
- 父子级关系：ul >li +tab
- 并列关系：div+p
- 带有类名或者id名标签：.pwd/#pwd +tab
- 批量生成带有顺序类名标签：.demo$5 +tab
    
    ```html
        <!--.demo$*5--->
        <div class="demo1"></div>
        <div class="demo2"></div>
        <div class="demo3"></div>
        <div class="demo4"></div>
        <div class="demo5"></div>
        <!-- div{测试案例}*5 -->
        <div>测试案例</div>
        <div>测试案例</div>
        <div>测试案例</div>
        <div>测试案例</div>
        <div>测试案例</div>
        <!-- div{测试案例$}*5 -->
        <div>测试案例1</div>
        <div>测试案例2</div>
        <div>测试案例3</div>
        <div>测试案例4</div>
        <div>测试案例5</div>
         <!-- .demo${测试案例$}*5 -->
        <div class="demo1">测试案例1</div>
        <div class="demo2">测试案例2</div>
        <div class="demo3">测试案例3</div>
        <div class="demo4">测试案例4</div>
        <div class="demo5">测试案例5</div>
    ```
    

## 快速生成CSS结构语法

采取简写形式生成

```css
/*w200 +tab*/
width: 200px;
/*lh20 +tab*/
line-height: 20px;
/*td +tab*/
text-decoration:
```

# CSS复合选择器

## 后代选择器

又称包含选择器，可以选择父元素的子元素

```html
<style>
    ol li{
        color: red;
    }
    ol li a{
	    text-decoration: none;
    }
</style>
<body>
	    <ol>
        <li>我是ol的子元素</li>
        <li>我是ol的子元素</li>
        <li><a href='#'>我是ol的子元素</li>
    </ol>
</body>
   
```

## 子选择器

最近一级子元素

```html
<style>
		/* 只能影响一级子元素 */
    .demo > a{
        color: red;
    }
</style>
<body>
    <div class="demo">
        <a href="#">我是一级子元素</a>
        <p>
            <a href="#">我是二级子元素</a>
        </p>
    </div>
</body>
```

## 并集选择器

```html
<head>
    <title>123</title>
    <style>
        /* div p ul内容 改成红色*/
        div,
        p, 
        .example li{
            color: green;
        }
        
    </style>
</head>
<body>
    <div>案例一</div>
    <p>案例二</p>
    <span>案例三</span>
    <ul class="example">
        <li>example1</li>
        <li>example2</li>
        <li>example3</li>
    </ul>
</body>
```

## 伪类选择器

### 链接伪类选择器

- 靠近文本链接变颜色
- 用冒号表示，例如:hover

```html
<head>
    <title>123</title>
    <style>
        /* 未访问链接 */
        a:link {
            color: red;
            text-decoration: none;
        }
        /* 已访问链接 */
        a:visited {
            color: green;
        }
        /* 鼠标移动到链接上 */
        a:hover {
            color: hotpink;
        }
        /* 鼠标按下未弹起 */
        a:active {
            color: blue;
        }
    </style>
</head>
<body>
    <a href="#">链接</a>
</body>
```

### :fous伪类选择器

一般<input>类才能获取

```html
<head>
    <title>123</title>
    <style>
        /* 聚焦后背景更改颜色 */
        input:focus {
            background-color: yellow;
        }
    </style>
</head>
<body>
    <input type="text"/>
</body>
```

# CSS元素显示模式

元素（标签）以什么方式进行显示

## 块元素

常见块元素：`<h1>-<h6>、<p>、<div>、<ul>、<ol>、<li>`

特点：

- 独占一行
- 高度、宽度、外边距、内边距可以设置
- 宽度默认是容器的100%
- 是一个容器及盒子，里面可以放行内或者块级元素

注意：

- 文字<p><h>不能使用块级元素
    
    ```html
    <p><div>这里有问题</div></p>
    ```
    

## 行内元素

常见行内元素：<a>、<strong>、<b>、<em>、<del>、<span>

特点：

- 一行可以显示多个
- 高宽设置无效
- 默认宽度为本身内容宽度
- 行内元素只能容纳文本或其他行内元素

注意：

- 链接里不能再放链接
- 特殊情况<a>里面可以放块元素

## 行内块元素

同时具有块元素和行内元素特点：<img/>、<input />、<td>

特点：

- 一行可以显示多个，之间有空隙 （行内元素特点）
- 默认宽度为本身内容宽度（行内元素特点）
- 高度、宽度、外边距、内边距可以设置 （块元素特点）

## 元素显示模式转换

一个模式的元素需要另一个模式的特性

- **display:block 行内元素转成块元素**
    
    ```html
        <style>
            a {
                /* 宽高本来是没用的（行内元素特性） */
                width: 150px;
                height: 50px;
                background-color: #000;
                /* 把行内元素a转换为块元素（块元素特性，能设置width） */
                display: block;
            }
        </style>
    </head>
    <body>
        <a href="#">链接</a>
    </body>
    ```
    
- **display:inline 行内元素转成块元素**
    
    ```html
        <style>
            div {
                width: 150px;
                height: 50px;
                background-color: red;
                /* 把块元素div转换为行内元素（可以一行放多个div） */
                display: inline;
            }
        </style>
    </head>
    <body>
        <div>我是块元素1</div>
        <div>我是块元素2</div>
    </body>
    ```
    
- **display:inline-block 行内元素转为行内块元素**
    
    ```html
        <style>
            span {
                width: 150px;
                height: 50px;
                background-color: red;
                /* 把行内元素span转换为行内块元素（可以一行放多个，还能调整宽高） */
                display: inline-block;
    
            }
        </style>
    </head>
    
    <body>
        <span>行内元素转为行内块元素</span>
        <span>行内元素转为行内块元素</span>
    </body>
    ```
    

# CSS背景

```html
    <style>
        div{
            width: 2000px;
            height: 1000px;
            /* 默认为透明transparent */
            background-color: red;

            /* 背景图片 */
            background-image: url('img/map.jpg');

            /* 背景图片默认平铺 */
            background-repeat: repeat;

            /* 背景图片位置 */
            /* 水平center 垂直top */
            background-position: center top;
            /* background-position: 20px 50px; */
            /* background-position: center; */

            /* 背景图像固定或者滚动 */
            background-attachment: fixed;
        }
    </style>
```

- 复合写法
    
    约定俗成：颜色 背景图片地址 背景平铺 背景图像滚动 图片位置
    
    ```css
    body{
    		background: black url('img/ai-icon.png') repeat fixed center top;
    }
    ```
    

# CSS三大特性

## 层叠性

- 层叠冲突：多个样式有相同属性，哪个样式离结构越近
- 层叠不冲突：都使用

## 继承性

- 子标签会继承父标签得某些样式（text-,font-,line-,color属性）
- 行高继承性 （这里的1.5指当前元素文字font-size大小的1.5倍）
    
    ![image.png](notion/img/CSS继承性.png)
    

## 优先级

- 同一元素指定多个选择器
- 选择器相同，就近原则，选择器不同，根据选择器权重
    
    ```html
    <head>
        <title>123</title>
        <style>
            div{
                color: pink !important;
            }
            .test{
                color: red;
            }
        </style>
    </head>
    
    <body>
        <div class="test">多个选择器</div>
    </body>
    ```
    
    ![image.png](notion/img/CSS优先级.png)
    

# CSS盒子模型

## 网页布局过程

1. 准备好网页元素，基本都是box
2. 使用CSS设置盒子样式，放到相应位置
3. 往盒子里装内容

## 盒子模型组成

- border 边框
- content 内容
- padding 内边距
- margin 外边距

![image.png](notion/img/CSS盒子模型.png)

```html
<head>
    <title>123</title>
    <style>
        div{
            color: black;
            width: 100px;
            height: 100px;
            /*border: 10px solid aqua*/
            border-width: 10px;
            border-style: solid;
            border-color: aqua;
            border-top:50px;
            /*合并相邻的边框*/
            border-collapse: collapse;
        }

    </style>
</head>

<body>
    <div>多个选择器</div>
</body>
```

## 外边距合并

![image.png](notion/img/CSS外边距合并1.png)

![image.png](notion/img/CSS外边距合并2.png)

## 清除内外边距

网页元素默认自带内外padding和margin

所以在布局前，首先要清除元素内外的边距：

```css
*{
	padding: 0;
	margin: 0;
}
```

## 圆角边框

```css
border-radius: 10px;
/*圆角矩形设置成高度的一半，就是椭圆形*/
border-radius: 50px;
/*可以写四个值，顺序为顺时针*/
border-radius: 10px 10px 50px 50px;
```

## 盒子阴影

```css
box-shadow: h-shadow v-shadow blur spread color inset;
text-shadow: h-shadow v-shadow blur color
```

![image.png](notion/img/CSS盒子阴影.png)

# CSS浮动

- 实际开发，一个页面包含这三种布局方式浮动可以改变默认布局方式
- 网页布局第一准则：多个块元素纵向排列 用标准流，多个块级元素横向排列找浮动

## 传统布局方式

- 标准流（普通流）：标签按照默认规定方式规定
    - 块元素独占一行
    - 行内元素会按照顺序排列
- 浮动
- 定位

## 为什么使用浮动

![image.png](notion/img/CSS浮动1.png)

![image.png](notion/img/CSS浮动2.png)

## 浮动语法

```css
float: none/left/right;
```

## 浮动特性

1. 脱离标准流的控制（脱标），不再保留原来的位置 （**要当作浮动，脱离了原本的层面，多了个涂层的感觉！**）
2. 如果多个盒子都设置了浮动，一行显示且顶端对齐。
3. 宽度不够就另起一行
4. 任何元素都可以浮动，且具有行内块元素特性
5. 结合父元素，一般策略：
    1. 先用标准流的父元素排列上下位置
    2. 之后内部子元素采取浮动排列左右位置

# Chrome调试工具

![image.png](notion/img/Chrome调试工具1.png)

![image.png](notion/img/Chrome调试工具2.png)

# 练习题

## 文本样式练习

<aside>
💡

02-CSS新闻页面.html

</aside>

## 元素显示模式练习

<aside>
💡

03-CSS元素显示模式练习.html

</aside>

## 盒子模型练习

<aside>
💡

04-CSS盒子模型练习.html

</aside>