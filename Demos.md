## Alpha254
### Downloads
- Alpha254 for Windows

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
			System::OepnLicenses();
		}
	}
}
```