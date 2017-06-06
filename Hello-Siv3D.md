# 🐣 The smallest Siv3D code
No window will be shown and the application exits immediately.
```cpp
# include <Siv3D.hpp>

void Main()
{

}
```

# 🏃 Running a main loop
<img src="https://github.com/Siv3D/File/blob/master/doc/tutorial/main-loop.png?raw=true" width="644" height="513">

`while (System::Update())` keeps looping until the window is closed or Esc key is pressed. The main loop runs with the same frequency as your monitor. 60, 120 or 144 FPS (frames per second) usually. FPS can be adjusted by calling `Graphics::SetTargetFrameRateHz()`.

```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {

    }
}
```

# 📝 Writing to the console output window
<table><tr><th>Visual Studio</th><th>Xcode</th></tr>
<tr><td><img src="https://github.com/Siv3D/File/blob/master/doc/tutorial/log-vs.png?raw=true" width="320" height="300"></td><td><img src="https://github.com/Siv3D/File/blob/master/doc/tutorial/log-xcode.png?raw=true" width="320" height="300"></td></tr></table>

`Log <<` prints text and value to the console output window of your IDE. On Visual Studio, console output window will not be activated for `Start Without Debugging`, but `Start Debugging`.

```cpp
# include <Siv3D.hpp>

void Main()
{
    Log << L"Hello, Siv3D!";

    Log << L"1 + 1 = " << (1 + 1);

    Log << Vec2(12.3, 45.6);

    Log << Rect(100, 200, 500, 300);

    Log << DateTime::Now();

    Log << Range(1, 10);

    while (System::Update())
    {

    }
}
```

# 📜 Writing to the application window
<img src="https://github.com/Siv3D/File/blob/master/doc/tutorial/print.png?raw=true" width="640" height="480">

`Print <<` prints text and value to the application window.

```cpp
# include <Siv3D.hpp>

void Main()
{
    Print << L"Hello, Siv3D!";

    Print << L"1 + 1 = " << (1 + 1);

    Print << Vec2(12.3, 45.6);

    Print << Rect(100, 200, 500, 300);

    Print << DateTime::Now();

    Print << Range(1, 10);

    while (System::Update())
    {

    }
}
```



# 📐  2D coordinate system
<img src="https://github.com/Siv3D/File/blob/master/doc/tutorial/window-coord.png?raw=true" width="676" height="529">

```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        Window::SetTitle(Cursor::Pos());
    }
}
```

# 🏀 Moving a circle

```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {
        Window::SetTitle(Cursor::Pos());

        Circle(Cursor::Pos(), 40).draw();
    }
}
```

# 🌈 Coloring the world
<img src="https://github.com/Siv3D/File/blob/master/doc/tutorial/colors.gif?raw=true" width="640" height="480">

```cpp
# include <Siv3D.hpp>

void Main()
{
    Graphics::SetBackground(Palette::White);

    double t = 0.0;

    while (System::Update())
    {
        t += System::DeltaTime();

        for (int32 i = 0; i < 36; ++i)
        {
            const double angle = i * 10_deg + t * 30_deg;

            const Vec2 pos = Circular(200, angle) + Window::Center();

            RectF(25).setCenter(pos).rotated(angle).draw(HSV(i * 10));
        }
    }
}
```




