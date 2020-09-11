### DisplayObject 
 *extends* **DisplayObjectContainer**  
继承自DisplayObjectContainer ，包含了DisplayObjectContainer 的所有属性和方法。

### 方法们
* **texture**：texture  
set/get 方法 ,设置或者获取当前显示对象的贴图

### sample
```javascript
import {DisplayObject,textureloader,stage} from 'miki'
const _texture=new textureloader();
_texture.load('http://www.image.jpg');
_texture.addEventListener('loaded',this.handleTextureLoaded,this);

......
handleTextureLoaded(e){
   const dis=new DisplayObject();
   dis.texture=_texture.texture;
   stage.addChild(dis);
}
```
先通过textureloader 加载素材  
素材加载完成后新建DisplayObject ，并设置贴图。  
往stage ，中增加新建的元素  
stage  是一个全局的DisplayObjectContainer 对象。所以可以通过addChild的方法怎加显示元素。  
  
[textureloader参考] (http://opensource.cnsuning.com/18131209/miki/wikis/textureloader)