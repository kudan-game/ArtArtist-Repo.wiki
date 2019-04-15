1 Texture 是在GameObjects之上，给予他们视觉效果的图片或者视频文件。

在2d工程中，unity 把任何图片或者视频文件认定为Sprite。（3d中认定为texture）

只要文件不超过要求的大小就可以import，包括psd或者tiff文件，unity会在其内部将这些文件flatten到合适大小，防止游戏过大。
这个操作不会影响到已经import的psd或者tiff源文件本身。 

2 Texture Importer
project视图中的图片或者视频的inspector即 Texture Importer。

Texture type: 就是决定将图片导入为一个什么类型的文件，可以根据类型更改其导入后的属性，

Default: 包含大部分texture导入的类型，也就是说将asset文件中的图片或视频更改为default的type，创建game object的时候，
大部分类型可以使用这个文件作为texture。（2d工程中只有sprite和 tilemap 所以好像这个类型不能用，只能用Sprite（2D and UI）这个类型）

Normal Map: 
