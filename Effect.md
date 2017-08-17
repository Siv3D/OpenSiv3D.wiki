### Effect 1

```cpp
# include <Siv3D.hpp>

struct FloatingNumber : IEffect
{
    Font m_font;

    Vec2 m_pos;

    int32 m_number;

    FloatingNumber(const Font& font, const Vec2& pos, int32 number)
        : m_font(font)
        , m_pos(pos)
        , m_number(number) {}

    bool update(double timeSec) override
    {
        m_font(m_number).drawAt(m_pos.movedBy(0, timeSec * -80), ColorF(HSV(100 - m_number, 1.0 - timeSec)));

        return timeSec < 1.0; // removed after 1.0 second
    }
};

void Main()
{
    const Font font(80, Typeface::Heavy);

    Effect effect;

    while (System::Update())
    {
        if (MouseL.down())
        {
            // add effect using lambda
            effect.add([center = Cursor::Pos()](double t) {
                Circle(center, 10 + t * 100).drawFrame(8, 0, ColorF(0.6, 0.8, 1.0, 1.0 - t));
                return t < 1.0; // removed after 1.0 second
            });
        }

        if (MouseR.down())
        {
            // add effect using IEffect
            effect.add<FloatingNumber>(font, Cursor::Pos(), Random(0, 100));
        }

        effect.update();
    }
}
```

### Effect 2

```cpp
# include <Siv3D.hpp>

void Main()
{
    Effect effect;

    while (System::Update())
    {
        const Vec2 p0 = Cursor::PreviousPos();
        const Vec2 p1 = Cursor::Pos();
        const int32 count = MouseL.pressed() ? 20 : 80;

        for (auto i : step(count))
        {
            const Vec2 from = p0.lerp(p1, i / static_cast<double>(count));
            const Vec2 v0 = Circular(Random(10.0, 100.0), Random(2_pi));

            effect.add([from, v0](double t){
                Triangle(from + v0 * t + t * t * Vec2(0, 320), 3, t * 100)
                    .draw(HSV(t * 120, 0.8, 1.0, 1.0 - t * t));
                return t < 1.0;
            });
        }

        RenderStateBlock2D blend(BlendState::Additive);
        effect.setSpeed(MouseL.pressed() ? 0.25 : 1.0);
        effect.update();
    }
}
```