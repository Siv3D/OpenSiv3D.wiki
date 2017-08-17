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

        return timeSec < 1.0; // effect will be removed after 1.0 second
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
                return t < 1.0; // effect will be removed after 1.0 second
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