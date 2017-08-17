```cpp
# include <Siv3D.hpp>

void Main()
{
    Graphics::SetBackground(ColorF(0.9, 0.95, 1.0));
    const RoundRect button(Arg::center(320, 300), 240, 100, 20);
    const Texture textureIcon(Icon(0xf021, 70));
    const Font font(80);

    DateTime time = DateTime::Now();
    Transition transition(0.4s, 0.2s);

    while (System::Update())
    {
        transition.update(button.mouseOver());

        if (button.leftClicked())
        {
            time = DateTime::Now();
        }

        font(time.format(L"HH:mm:ss")).drawAt(320, 140, ColorF(0.2));

        button
            .drawShadow(Vec2(2, 2), 12, 2)
            .draw(Palette::Skyblue.lerp(Palette::White, transition.easeOut()))
            .drawFrame(1, 1, ColorF(0.7, 0.8, 0.9));

        textureIcon.drawAt(button.center(), ColorF(0.2));
    }
}
```