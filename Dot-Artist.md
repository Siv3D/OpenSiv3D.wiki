## Monochrome
<img src="https://github.com/Siv3D/File/blob/master/doc/exmaple/dot-artist-mono.png?raw=true" width="640" height="480">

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
# include <Siv3D.hpp>

void Main()
{
    const int32 dotSize = 40;

    Grid<int32> dots(Window::Size() / dotSize);

    const Array<Color> colors = {
        Palette::White, HSV(0), HSV(40), HSV(80), HSV(120), HSV(160),
        HSV(200), HSV(240), HSV(280), HSV(320), Palette::Gray, Palette::Black,
    };

    Graphics::SetBackground(ColorF(0.9));

    while (System::Update())
    {
        for (auto p : step(dots.size()))
        {
            const Rect rect(p * dotSize, dotSize);

            if (rect.leftClicked())
            {
                ++dots[p] %= colors.size();
            }
            else if (rect.rightClicked())
            {
                dots[p] = 0;
            }

            rect.stretched(-1).draw(colors[dots[p]]);
        }
    }
}
```