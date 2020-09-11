### textureloader
*extends*  **loader**
贴图加载类。  
textureloader 用于在游戏过程中动态加载一些贴图素材。

### 属性们

*  **texture**：texture  
set/get 方法，设置以及获取贴图。默认情况下在load完成之后会自动调用set方法。   
通常情况下，它被设置化为一个HtmlImageElemet对象

### 方法们

* **load (src:string)**：
加载资源

### 事件们
* **loaded**
图片素材加载完成事件

### sample
```javascript
import {DisplayObject,textureloader,stage} from 'miki'
//新建textureloader
const _texture=new textureloader();
//加载
_texture.load('http://www.image.jpg');
//监听loaded事件
_texture.addEventListener('loaded',this.handleTextureLoaded,this);

......
handleTextureLoaded(e){
   const dis=new DisplayObject();
   dis.texture=_texture.texture;
   stage.addChild(dis);
}
```
#### [DisplayObject 参考](http://opensource.cnsuning.com/18131209/miki/wikis/displayobject)