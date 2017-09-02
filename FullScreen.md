```cpp
# include <Siv3D.hpp>
# include <HamFramework.hpp>

namespace App
{
    // target resolution
    constexpr Size BaseSize(720, 720);

    void SetupFullScreen()
    {
        ScalableWindow::SetBaseSize(BaseSize);

        const auto[displayIndex, displayMode]
            = OptimalScreen::Get(OptimalScreen::Preference::AspectMin, BaseSize);

        Graphics::SetFullScreen(true, displayMode.size, displayIndex, displayMode.refreshRateHz);

        Print << displayIndex << L":" << displayMode.size << L"@" << displayMode.refreshRateHz;
    }
}

void Main()
{
    App::SetupFullScreen();

    Graphics::SetBackground(ColorF(0.7, 0.9, 0.8));

    const Font font(40);

    while (System::Update())
    {
        const auto transformer = ScalableWindow::CreateTransformer();

        Circle(Cursor::Pos(), 100).draw();

        font(Cursor::Pos()).draw(40, 40, ColorF(0.4));

        ScalableWindow::DrawBlackBars();
    }
}
```