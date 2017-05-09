## Monochrome
```cpp
# include <Siv3D.hpp>

void Main()
{
    const int32 dotSize = 40;

    Grid<int32> dots(Window::Size() / dotSize);

    Graphics::SetBackground(Palette::White);

    while (System::Update())
    {
        for (auto p : step(dots.size()))
        {
            const Rect rect(p * dotSize, dotSize);

            if (rect.leftClicked())
            {
                ++dots[p] %= 4;
            }

            rect.stretched(-1).draw(ColorF(0.95 - dots[p] * 0.3));
        }
    }
}
```

## Color

```cpp


```