### Graphics::SetTargetFrameRateHz()

```cpp
# include <Siv3D.hpp>

void Main()
{
    Graphics::SetTargetFrameRateHz(120);

    Graphics::SetBackground(Palette::White);

    double t = 0.0;

    while (System::Update())
    {
        Window::SetTitle(Profiler::FPS(), L"FPS");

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

### RenderState and Viewport
```cpp
# include <Siv3D.hpp>

void Main()
{
    const Array<Circle> circles(20, Arg::generator = []()
    {
        return Circle(RandomVec2(320, 240), 40);
    });

    RenderStateBlock2D blend(BlendState::Additive);

    while (System::Update())
    {
        for (auto i : step(4))
        {
            ViewportBlock2D viewport(i % 2 * 320, i / 2 * 240, 320, 240);

            for (const auto& circle : circles)
            {
                circle.draw(HSV(i * 90 + 45, 0.5));
            }
        }

        Circle(Cursor::Pos(), 80).draw();
    }
}
```