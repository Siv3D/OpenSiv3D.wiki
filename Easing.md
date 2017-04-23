```cpp
# include <Siv3D.hpp>

void Main()
{
    const Vec2 a(80, 240), b(560, 240);

    Vec2 from = a, to = b;

    Stopwatch stopwatch;

    while (System::Update())
    {
        if (MouseL.down())
        {
            stopwatch.start();
        }

        const double t = Min(stopwatch.ms() / 1000.0, 1.0);

        const Vec2 pos = EaseInOut(Easing::Quart, from, to, t);

        RectF(80).setCenter(pos).draw();

        if (t == 1.0)
        {
            stopwatch.reset();

            std::swap(from, to);
        }
    }
}
```