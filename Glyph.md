```cpp
# include <Siv3D.hpp>

void Main()
{
    Graphics::SetBackground(ColorF(0.9, 0.95, 1.0));

    const Rect clientRect = Window::ClientRect();
    const String cs = L"、。！？,.!?";
    const String text = L"吾輩は猫である。名前はまだ無い。\nどこで生れたかとんと見当がつかぬ。何でも薄暗いじめじめした所でニャーニャー泣いていた事だけは記憶している。吾輩はここで始めて人間というものを見た。しかもあとで聞くとそれは書生という人間中で一番獰悪な種族であったそうだ。この書生というのは時々我々を捕えて煮て食うという話である。しかしその当時は何という考もなかったから別段恐しいとも思わなかった。ただ彼の掌に載せられてスーと持ち上げられた時何だかフワフワした感じがあったばかりである。掌の上で少し落ちついて書生の顔を見たのがいわゆる人間というものの見始であろう。";
    
    Vec2 startPos(20, 20);
    int32 fontSize = 24;
    Font font(fontSize);
    double scroll = 0.0;

    while (System::Update())
    {
        if (MouseL.down() && fontSize < 40)
        {
            fontSize += 2;
            font = Font(fontSize);
        }
        else if (MouseR.down() && fontSize > 6)
        {
            fontSize -= 2;
            font = Font(fontSize);
        }

        scroll = (scroll + Mouse::Wheel() * 8) * 0.8;
        startPos.y -= scroll;
        
        Vec2 penPos(startPos);

        for (const auto glyph : font(text))
        {
            if (glyph.codePoint == U'\n')
            {
                penPos.x = startPos.x;
                penPos.y += font.height();
                continue;
            }
            else if (penPos.x + glyph.xAdvance > 610
                && !cs.includes(static_cast<wchar>(glyph.codePoint)))
            {
                penPos.x = startPos.x;
                penPos.y += font.height();
            }

            if (glyph.texture.region(penPos + glyph.offset).intersects(clientRect))
            {
                glyph.texture.draw(penPos + glyph.offset, ColorF(0.2));
            }

            penPos.x += glyph.xAdvance;
        }
    }
}
```