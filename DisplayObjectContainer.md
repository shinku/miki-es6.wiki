### DisplayObjectContainer
####  显示列表容器
显示列表容器是所有页面上可是元素的基类。

### 属性们

*  **childNumber** ： number   
  get 方法 所有当前显示对象的子对象的数量

*  **mask**  ：DisplayObjectContainer   
  set 方法，设置当前元素的遮罩。传递一个DisplayObjectContainer 为参数。类似于css3 的masker 


*  **touchable**: boolean  
   set/get 方法。读/写 当前元素是否可点击

*  **alpha**：number    
  set/get 方法。设置透明度，范围0-1,默认为1

*  **visible** ：boolean    
 set/get 方法。设置是否可见，范围true/false；默认为true

*  **scaleX** ：number   
 set/get 方法。设置横向缩放,范围0-1,默认为1

*  **scaleY** ：number  
 set/get 方法。设置竖向缩放,范围0-1,默认为1

*  **width** ：number  
 set/get 方法。设置宽度，默认为当前显示元素贴图素材的宽度

*  **height** ：number  
 set/get 方法。设置高度，默认为当前显示元素贴图素材的高度

*  **x** ：number  
 set/get 方法。设置以canvas左上角为起始点的 横向坐标，初始化为0

*  **y** ：number  
 set/get 方法。设置以canvas左上角为起始点的 纵向坐标，y越大，越接近canvas的底部。初始化为0

* **rotation** :number  
 set/get 方法。设置元素的旋转角度

### 方法们
* **addChild(child:DisplayObjectContainer)**  ：  
增加子元素。子元素也是一个DisplayObjectContainer对象。

* **removeChild(child:DisplayObjectContainer)**  
删除一个元素

* **changeIndex(a:DisplayObjectContainer,b:DisplayObjectContainer)**  
替换两个元素的层级

* **hasChild(child:DisplayObjectContainer)**:boolean  
判断是否包含某显示元素

* **getChildDepth(child:DisplayObjectContainer)**:number  
获取某child元素在当前displayobject 内的层级。-1表示 不包含当前child

* **removeChildAt(index:number)**  
删除特定层级的子元素

* **removeAllChild()**  
删除所有的子元素

* **localToGlobal(p:[mikipoint](http://opensource.cnsuning.com/18131209/miki/wikis/mikipoint))**:[mikipoint](http://opensource.cnsuning.com/18131209/miki/wikis/mikipoint)  
当前元素内局部坐标转化为舞台全局坐标

* **globalToLocal(p:[mikipoint](http://opensource.cnsuning.com/18131209/miki/wikis/mikipoint))**:[mikipoint](http://opensource.cnsuning.com/18131209/miki/wikis/mikipoint)  
全局坐标转化为当前元素的局部坐标（未完成）
### framesSprite
*extends*    **[DisplayObject](http://opensource.cnsuning.com/18131209/miki/wikis/displayobject)**

framesSprite 是序列帧播放的类。继承自DisolayOject 。这也意味着他又DisplayObjcet 拥有的公开方法和属性。    
#### 方法们

* **addTag (texure:texture,tagename:string)**
增加贴图。tagname为帧的名称。texture 可以是一个textureloader的texture对象，也可以是一个resource.getResourceByName方法获取的texture对象
* **addTagByGroup(group:Array,tagname:strinf)**  
增加贴图列表，group可以是一个resource.getResourceByGroupName 方法获取到的贴图数组。
* **playTagName(tagname:string,isLoop:boolean=true)**  
    播放特定标签的序列帧  
    tagname:通过addTag或者addTagByGroup增加的tagname    
    isLoop：是否循环播放，默认为循环播放
* **pause()**  
暂停播放   

#### sample 1   

```javascript
//通过addTag 添加序列帧资源
import {frameSprite,resource} from 'miki';

......首先进行一些资源载入的初始化工作

//mysprite 继承
class mysprite extends frameSprite{
   constructor(){
        super();
         this.addEventListener('addedtostage',this.handleAdded,this);
        for(var i=1;i<=13;i++)
        {
            //假设已经又了以名为cow1-cow13的一批资源。通过resource.getResourceByName获取资源。
            let texture=resource.getResourceByName(`cow/${i}`);
            //增加为名walkcow的animation tag
            this.addTag(texture.texture,'walkcow');
        }
       
   }
   handleAdded(e){
      //按顺序播放名为walkcow的一批贴图资源
      this.playTagName('walkcow');
   }
}

......
const _cow =new mysprite ();
stage.addChild(_cow);

```

#### sample2

```javascript
//通过addTag 添加序列帧资源
import {frameSprite,resource} from 'miki';

......首先进行一些资源载入的初始化工作

//mysprite 继承
class mysprite extends frameSprite{
   constructor(){
        super();
         this.addEventListener('addedtostage',this.handleAdded,this);
         let group=resource.getResourceByGroupName('coins');
        this.addTagByGroup(group,'init');
        this.addEventListener('addedtostage',this.handleAdded,this);
       
   }
   handleAdded(e){
      //按顺序播放名为init的一批贴图资源
      this.playTagName('init');
   }
}

......
const _cow =new mysprite ();
stage.addChild(_cow);

```
资源加载的方式可以通过
resource 对象描述查看