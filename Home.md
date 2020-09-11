
### MIKI 教程
miki 游戏引擎用于在以融合 VUE 或者 react 脚手架的游戏引擎解决方案。
使得日常互动游戏项目的开发中，游戏部分以组件形式存在于项目中。
优点在于：
* 1.脚手架的融合性 直接通过 es6  import 的方式引入游戏模块
* 2.戏业务不再独立：跟以上所述类似，游戏部分可以更加方便的调用脚手架的组件，反之亦然。
* 3.游戏使用到的素材也可以在整个应用中与脚手架共享。
*  以上特征都集中在一点：融合性更高，以意味着对游戏的部分拥有更高的管制权限。  

## MIKI 游戏引擎使用方式
### 基本介绍
 MIKI 是一套纯es6 开发的游戏引擎。目的之为了和vue以及react（es6） 框架出的游戏项目做到更好的融合性
###### 暂时不支持 骨骼动画和graphics。
### 目前版本的miki 引入方式
```javascript
import {miki,resource,stage,frameSprite,sprite,textField} from '@/lib/MIKI/index.js'
```
以上包含了所有目前miki 可用的游戏相关模块
游戏初始化：以vue 为例：
```html
//创建vue组件
<template>
    <div class="stage" style="margin:0 auto;height:1200px;">
       <!--游戏组件容器，将会在class 为canvas的位置放置canvas画布-->
        <div class="mycanvas" ref="farm" width='750' height='1200'></div>
    </div>
</template>
```
初始化游戏
```javascript
import {miki,resource,stage,frameSprite,sprite,textField} from '@/lib/MIKI/index.js'
......

//初始化canvas
this.canvas=document.createElement('canvas');
//dom中增加canvas 
document.getElementByClass('mycanvas')[0].appendChild(this.canvas);
//miki 初始化
//默认开启webgl。如果不支持webgl，会自动降级至 2d渲染
 miki.init(this.canvas,'webgl','h5');
//开始渲染。一般在场景素材都加载完成之后调用
 miki.render();
```
以上只是做到了miki的初始化，页面上除了白屏什么都看不到。
接下来将告知如何往画面上添加游戏元素。

miki中有3个重要的模块：
+ 以DisplayObjectContainer为主并在此基础上扩展的"显示列表系统"
+ resource 素材管理系统
+ render 渲染系统。