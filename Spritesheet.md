### Spritesheet

Spritesheets are essential for every game project. e is providing TextureLoaders to load 
textures into memory and helping you managing them. The engine is currently support two different
TextureLoaders.

#### StaticTextureLoader (less CPU intensive/more RAM intensive) 

A StaticTextureLoader is most simple solution you can come up with. It is just loading the image
from the providing path and storing it as BufferedImage in memory.

```java
String path = /** Path to your spritesheet. **/;

int width /** The width of one tile in the spritesheet. **/; 
int height /** The height of one tile in the spritesheet. **/; 


TextureLoader loader = new StaticTextureLoader(new File(path), width, height);
```

#### DynamicTextureLoader (more CPU intensive/less RAM intensive)

The DynamicTextureLoader keeps only actively used textures uncompressed (!) in memory as BufferedImage, all other
parts of the sprite sheet will be stored as compressed (!) image, if the program requests a image that is not in-cache
the TextureLoader will uncompress the requested part and create a new BufferedImage.

The DynamicTextureLoader is useful if you are dealing with large sprite sheets, but you are only using parts of it
while rendering, if you are using huge parts of the sprite sheet at the same time, than you should use the
StaticTextureLoader.   


```java
String path = /** Path to your spritesheet. **/;

int width /** The width of one tile in the spritesheet. **/; 
int height /** The height of one tile in the spritesheet. **/; 
int time = /** The time in the delta unit provided in Settings to store a image in cache.  **/;

TextureLoader loader = new DynamicTextureLoader(new File(path), width, height, time);
```