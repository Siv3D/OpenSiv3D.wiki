## The smallest Siv3D code
✅ No window  
✅ Exits immediately  
```cpp
# include <Siv3D.hpp>

void Main()
{

}
```

## Running a main loop
✅ A window appears  
✅ The main loop runs at 60 FPS (frames per second)  
```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {

    }
}
```