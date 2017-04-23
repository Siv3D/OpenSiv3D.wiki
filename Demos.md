# Alpha254
Improve your image quality on Twitter. Alpha254 adds a transparency pixel on your image to prevent it compressing into a JPEG.

### How to use
- Drag and drop your image into the window.
- The image with a transparency pixel will be saved as (original name)_a.png.

### Downloads
- [Alpha254 for Windows](https://github.com/Siv3D/OpenSiv3D/wiki/demos/Alpha254.zip)
- [Alpha254 for macOS](https://github.com/Siv3D/OpenSiv3D/wiki/demos/Alpha254mac.zip)
- [Alpha254 for Linux](https://github.com/Siv3D/OpenSiv3D/wiki/demos/alpha254_linux.zip) (Thanks @wynd2608)

### Source code
Build with [OpenSiv3D v0.1.0](https://github.com/Siv3D/OpenSiv3D)

```cpp
# include <Siv3D.hpp>

void Main()
{
    Logger::RemoveLogOnExit();
    Window::SetTitle(L"Alpha254 | [L] License [Esc] Close");
    
    while (System::Update())
    {
        for (const auto& drop : DragDrop::GetDroppedFilePaths())
        {
            if (Image image{ drop.path })
            {
                image[image.size() - Point(1, 1)].a = 254;
                image.save(FileSystem::ParentPath(drop.path)
                    + FileSystem::BaseName(drop.path) + L"_a.png");
            }
        }

        if (KeyL.down())
        {
            System::ShowLicenses();
        }
    }
}
```