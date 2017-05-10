# Drawing a texture
```cpp
# include <Siv3D.hpp>

void Main()
{
    // create a texture from the image file
    const Texture texture(L"Example/Windmill.png");

    while (System::Update())
    {
        // draw the texture
        texture.draw();
    }
}
```