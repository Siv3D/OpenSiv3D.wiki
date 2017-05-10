# 🖼 Drawing a texture
<img src="https://github.com/Siv3D/File/blob/master/doc/tutorial/draw-a-texture.png?raw=true" width="640" height="480">

```cpp
# include <Siv3D.hpp>

void Main()
{
    // create a texture from the image file
    const Texture texture(L"example/windmill.png");

    while (System::Update())
    {
        // draw the texture
        texture.draw();
    }
}
```