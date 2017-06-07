人気のつぶやきを作って遊べます。

### Downloads
- [Ninkitter for Windows](https://github.com/Siv3D/File/blob/master/doc/demo/Ninkitter/Ninkitter.zip?raw=true)
- Ninkitter for macOS (準備中 6/9 頃公開)

### Source code
Build with [OpenSiv3D v0.1.4](https://github.com/Siv3D/OpenSiv3D)

```cpp
//----------------------------------------------------------------------------------------
//
//  Copyright (c) 2017 Ryo Suzuki
//
//  Licensed under the MIT License.
//
//  Permission is hereby granted, free of charge, to any person obtaining a copy
//  of this software and associated documentation files(the "Software"), to deal
//  in the Software without restriction, including without limitation the rights
//  to use, copy, modify, merge, publish, distribute, sublicense, and / or sell
//  copies of the Software, and to permit persons to whom the Software is
//  furnished to do so, subject to the following conditions :
//
//  The above copyright notice and this permission notice shall be included in
//  all copies or substantial portions of the Software.
//
//  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
//  IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
//  FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.IN NO EVENT SHALL THE
//  AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
//  LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
//  OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
//  THE SOFTWARE.
//
//----------------------------------------------------------------------------------------

# include <Siv3D.hpp>

const Color gray = { 170, 184, 194 };

struct TextBox
{
protected:

    Font m_font;

    RectF m_rect;

    String m_text;

    Color m_textColor;

    size_t m_cursorIndex = 0;

    Stopwatch m_leftPress, m_rightPress;

    bool m_onEditText = false;

public:

    TextBox() = default;

    TextBox(const Font& font, const Rect& rect, const String& text, const Color& textColor)
        : m_font(font)
        , m_rect(rect)
        , m_text(text)
        , m_textColor(textColor)
    {
        if (m_rect.w == 0)
        {
            m_rect.w = Max(m_font(m_text).region().w, 10.0);
        }
    }

    void update()
    {
        if (m_onEditText)
        {
            if ((KeyControl + KeyV).down() || (KeyCommand + KeyV).down())
            {
                String clipboardText;

                if (Clipboard::GetText(clipboardText))
                {
                    m_text.append(clipboardText);

                    if (m_text.size() > 140)
                    {
                        m_text.resize(140);
                    }
                }
            }

            const RoundRect rr = RoundRect(m_rect, 2).stretched(0, 5, 0, 1);
            rr.drawShadow(Vec2(0, 0), 6, 2, ColorF(0.2, 0.6, 1.0, 1.0));
            rr.draw();
            rr.drawFrame(1.0, Palette::Blue);

            m_cursorIndex = TextInput::UpdateText(m_text, m_cursorIndex, TextInputMode::AllowBackSpace);

            const String markedText = TextInput::GetMarkedText();
            const std::u32string textUTF32 = m_text.toUTF32();
            const Array<int32> xAdvances = m_font(m_text).getXAdvances();

            if (!markedText)
            {
                if (0 < m_cursorIndex && (KeyLeft.down() || (KeyLeft.pressedDuration() > 0.33s && m_leftPress > 0.06s)))
                {
                    --m_cursorIndex;
                    m_leftPress.restart();
                }

                if (m_cursorIndex < textUTF32.size() && (KeyRight.down() || (KeyRight.pressedDuration() > 0.33s && m_rightPress > 0.06s)))
                {
                    ++m_cursorIndex;
                    m_rightPress.restart();
                }
            }

            int32 xOffset = 0;
            for (auto i : step(m_cursorIndex))
            {
                xOffset += xAdvances[i];
            }

            const double textOffset = m_font(m_text).draw(m_rect.pos, m_textColor).w;

            const RectF markedRegion = m_font(markedText).draw(m_rect.x + textOffset, m_rect.y, Color(100));

            markedRegion.bottom().movedBy(0, -2).draw(2, Color(80));

            RectF(m_rect.x + xOffset + markedRegion.w, m_rect.y, 2, m_font.height() - 4).draw(ColorF(0));

            if (!markedText && MouseL.down() && !m_rect.mouseOver())
            {
                m_onEditText = false;
            }
        }
        else
        {
            if (m_rect.mouseOver())
            {
                m_rect.draw(Color(230, 240, 250));
            }

            if (m_rect.leftClicked())
            {
                m_onEditText = true;
                m_cursorIndex = m_text.num_codePoints();
            }
        }
    }
};

class TweetBox : TextBox
{
public:

    using TextBox::TextBox;

    void update()
    {
        TextBox::update();

        if (!m_onEditText)
        {
            Vec2 penPos(m_rect.pos);
            bool onTag = false;

            for (const auto& glyph : m_font(m_text))
            {
                if (glyph.codePoint == U'#' || glyph.codePoint == U'@')
                {
                    onTag = true;
                }
                else if (onTag && glyph.codePoint == U' ')
                {
                    onTag = false;
                }

                glyph.texture.draw(penPos + glyph.offset, onTag ? Color(0, 132, 180) : m_textColor);

                penPos.x += glyph.xAdvance;
            }
        }
    }
};

class NameBox : TextBox
{
public:

    using TextBox::TextBox;

    void update()
    {
        TextBox::update();

        m_rect.w = Max(m_font(m_text).region().w, 10.0);

        if (!m_onEditText)
        {
            m_font(m_text).draw(m_rect.pos, m_textColor);
        }
    }

    double getWidth() const
    {
        if (m_onEditText)
        {
            const String markedText = TextInput::GetMarkedText();
            return m_rect.w + m_font(markedText).region().w;
        }
        else
        {
            return m_rect.w;
        }
    }
};

class IDBox : TextBox
{
public:

    using TextBox::TextBox;

    void setX(const double x)
    {
        m_rect.x = static_cast<int32>(x);
    }

    void update()
    {
        TextBox::update();

        m_rect.w = Max(m_font(m_text).region().w, 10.0);

        if (!m_onEditText)
        {
            m_font(m_text).draw(m_rect.pos, m_textColor);
        }
    }

    double getWidth() const
    {
        return m_rect.w;
    }
};

class DateBox : TextBox
{
public:

    using TextBox::TextBox;

    void setX(const double x)
    {
        m_rect.x = static_cast<int32>(x);
    }

    void update()
    {
        TextBox::update();

        m_rect.w = Max(m_font(m_text).region().w, 10.0);

        if (!m_onEditText)
        {
            m_font(m_text).draw(m_rect.pos, m_textColor);
        }
    }

    double getWidth() const
    {
        return m_rect.w;
    }
};

class Item
{
protected:

    Texture m_texture;

    Font m_font;

    Color m_color;

    Point m_pos;

    int32 m_count = 0;

    double s = 0, v = 0;

public:

    Item() = default;

    Item(const Texture& texture, const Font& font, const Color& color, const Point& pos)
        : m_texture(texture)
        , m_font(font)
        , m_color(color)
        , m_pos(pos) {}

    void update(bool fill)
    {
        const Rect rect(m_pos - Point(20, 20), 140, 40);
        const int32 delta = m_count < 100 ? 1 : m_count < 1000 ? 3 : m_count < 5000 ? 7 : m_count < 20000 ? 11 : 33;

        if (rect.leftClicked())
        {
            ++m_count;
            s = -0.2;
        }
        else if (rect.mouseOver() && MouseL.pressedDuration() > 0.3s)
        {
            m_count += delta;
        }

        if (m_count > 0 && rect.rightClicked())
        {
            --m_count;
        }
        else if (m_count > 0 && rect.mouseOver() && MouseR.pressedDuration() > 0.3s)
        {
            m_count -= delta;
        }

        const Color color = (rect.mouseOver() || fill) ? m_color : gray;

        m_texture.scale(1.0 + s).drawAt(m_pos, color);

        if (m_count)
        {
            m_font(ThousandsSeparate(m_count)).draw(m_pos + Point(28, -14), color);
        }

        v = (v - s) * 0.5;

        s = (s + v);
    }
};


class ModeButton : public Item
{
public:

    using Item::Item;

    void update()
    {
        const Rect rect(m_pos - Point(20, 20), 140, 40);

        if (rect.leftClicked())
        {
            ++m_count %= 8;

            s = -0.2;
        }

        const Color color = rect.mouseOver() ? m_color : gray;

        if (m_count % 8 >= 4)
        {
            m_texture.scale(1.0 + s).drawAt(m_pos, color);
        }
        else
        {
            const Point base = m_pos + Point(-14, 12);
            RectF(Arg::bottomLeft = base, 7, 16 * (1.0 + s)).draw(gray);
            RectF(Arg::bottomLeft = base.movedBy(9, 0), 7, 26 * (1.0 + s)).draw(gray);
            RectF(Arg::bottomLeft = base.movedBy(18, 0), 7, 21 * (1.0 + s)).draw(gray);
        }

        v = (v - s) * 0.5;
        s = (s + v);
    }

    int32 getFill() const
    {
        return m_count;
    }
};

void Main()
{
    Window::Resize(840, 640);
    Window::SetTitle(L"ニンキッター");
    Graphics::SetBackground(Palette::White);
    Cursor::SetStyle(CursorStyle::Hand);
    DragDrop::AcceptText(false);
    Logger::RemoveLogOnExit();

    const Font fontName(22, Typeface::Bold);
    const Font fontTweet(22, Typeface::Regular);
    const Font fontItem(23, Typeface::Bold);
    const Font fontPlayTime(18, Typeface::Regular);
    const Font fontGIF(18, Typeface::Heavy);

    Array<Item> items =
    {
        Item(Texture(Icon(0xf112, 32)), fontItem, Color(29, 161, 242), Point(145, 550)),
        Item(Texture(Icon(0xf079, 35)), fontItem, Color(23, 191, 99), Point(285, 550)),
        Item(Texture(Icon(0xf004, 30)), fontItem, Color(226, 38, 77), Point(425, 550)),
    };

    ModeButton modeButton(Texture(Icon(0xf0e0, 32)), fontItem, Color(0, 132, 180), Point(565, 550));

    const Texture check(Icon(0xf00c, 14));
    const Texture texturePlay(Icon(0xf04b, 42));
    const Texture textureDown(Icon(0xf078, 32));
    const Texture textureFile(Icon(0xf1c5, 60));
    Texture textureIcon(Image(120, 120, Palette::Skyblue));
    Texture textureImage(Image(120, 120, Palette::Skyblue));
    bool dropped = false;

    TweetBox tweet(fontTweet, Rect(130, 65, 660, 40), L"今日もいい天気 #ニンキッター", Color(20, 23, 26));
    NameBox name(fontName, Rect(130, 36, 0, 28), L"ニンキッター", Color(20, 23, 26));
    IDBox id(fontTweet, Rect(130, 36, 0, 28), L"@Ninkitter", Color(101, 119, 134));
    DateBox date(fontTweet, Rect(130, 36, 0, 28), Date::Today().format(L"M月d日"), Color(101, 119, 134));
    bool hasOfficialMark = false;
    int32 mediaMode = 0;
    int32 moveiLength = 83;

    const RoundRect iconRegion(50, 40, 70, 70, 8);
    const RoundRect imageRegion(130, 110, 660, 408, 10);
    const RoundRect timeRegion(RectF(Arg::bottomLeft = imageRegion.rect.bl().movedBy(10, -10), 56, 25), 4);
    const double aspect = imageRegion.w / imageRegion.h;
    double imageOffset = 0.5;

    const Circle menuCircle(776, 48, 16);
    bool menuDisplayed = false;

    while (System::Update())
    {
        imageOffset = Clamp(imageOffset + Mouse::Wheel() * 0.01, 0.0, 1.0);

        if (iconRegion.leftClicked())
        {
            hasOfficialMark = !hasOfficialMark;
        }

        iconRegion(textureIcon).draw();

        if (iconRegion.mouseOver())
        {
            iconRegion.draw(AlphaF(0.3));
        }

        double xOffset = 130 + name.getWidth() + 4;

        if (hasOfficialMark)
        {
            Shape2D::NStar(8, 10, 9, Vec2(xOffset + 10, 51)).draw(Color(29, 161, 242));
            check.drawAt(xOffset + 10, 51);
            xOffset += 20;
        }

        xOffset += 4;
        id.setX(xOffset);
        xOffset += id.getWidth() + 4;
        xOffset += fontTweet(L"・").draw(xOffset, 36, Color(101, 119, 134)).w + 12;
        date.setX(xOffset);
        date.update();

        name.update();
        id.update();
        tweet.update();

        {
            const double imageAspect = static_cast<double>(textureImage.width()) / textureImage.height();

            TextureRegion texture;

            if (imageAspect < aspect)
            {
                const double h = textureImage.width() / aspect;
                texture = textureImage(0, (textureImage.height() - h) * imageOffset, textureImage.width(), h);
            }
            else
            {
                const double w = textureImage.height() * aspect;
                texture = textureImage((textureImage.width() - w) * imageOffset, 0, w, textureImage.height());
            }

            imageRegion(texture).draw().drawFrame(1.5, 0, Color(229));
        }

        if (!dropped)
        {
            textureFile.drawAt(imageRegion.rect.center().movedBy(0, 100));
            fontTweet(L"画像ファイルをドラッグ&ドロップ").drawAt(imageRegion.rect.center().movedBy(0, 160));
        }

        if (!menuDisplayed && imageRegion.leftClicked() && !(mediaMode == 1 && timeRegion.mouseOver()))
        {
            ++mediaMode %= 3;
        }

        if (mediaMode)
        {
            Circle(imageRegion.rect.center(), 36)
                .draw(Color(29, 161, 242, 210))
                .drawFrame(1, 10, Color(255));
            texturePlay.drawAt(imageRegion.rect.center().movedBy(4, 0));

            timeRegion.draw(Color(10, 8, 15, 200));

            if (mediaMode == 1)
            {
                fontPlayTime(L"{}:{:0>2}"_fmt(moveiLength / 60, moveiLength % 60)).draw(148, 484);
            }
            else
            {
                fontGIF(L"GIF").draw(153, 484);
            }
        }

        if (!menuDisplayed && mediaMode == 1 && timeRegion.mouseOver())
        {
            timeRegion.draw(AlphaF(0.3));

            if (MouseL.down() || (MouseL.pressed() && MouseL.pressedDuration() > 0.3s))
            {
                ++moveiLength;
            }
            else if (MouseR.down() || (MouseR.pressed() && MouseR.pressedDuration() > 0.3s))
            {
                --moveiLength;
            }

            moveiLength = Clamp(moveiLength, 0, 599);
        }

        const int32 fill = modeButton.getFill();
        items[0].update(false);
        items[1].update(fill & 1);
        items[2].update(fill & 2);
        modeButton.update();

        if (const auto dragOver = DragDrop::DragOver())
        {
            if (dragOver->itemType == DragItemType::FilePaths)
            {
                if (dragOver->pos.intersects(iconRegion))
                {
                    iconRegion.draw(AlphaF(0.4));
                }
                else if (dragOver->pos.intersects(imageRegion))
                {
                    imageRegion.draw(AlphaF(0.4));
                }
            }
        }

        if (const auto droppedItems = DragDrop::GetDroppedFilePaths())
        {
            const auto& droppedItem = droppedItems[0];

            if (droppedItem.pos.intersects(iconRegion))
            {
                if (const Texture t{ droppedItem.path, TextureDesc::Mipped })
                {
                    textureIcon = t;
                }
            }
            else if (droppedItem.pos.intersects(imageRegion))
            {
                if (const Texture t{ droppedItem.path, TextureDesc::Mipped })
                {
                    textureImage = t;
                    dropped = true;
                }
            }
        }

        if (menuDisplayed)
        {
            const RoundRect menuRect(540, 80, 250, 170, 4);
            menuRect.drawShadow(Vec2(0, 0), 8, 1);
            menuRect.draw();

            const RectF licenceRegion = fontTweet(L"📃 ライセンス情報").region(555, 100);

            if (licenceRegion.mouseOver())
            {
                RectF(menuRect.x, 90, menuRect.w, 50).draw(Color(230, 240, 250));
            }

            fontTweet(L"📃 ライセンス情報").draw(555, 100, Color(0, 132, 180));
            if (licenceRegion.leftClicked())
            {
                System::ShowLicenses();
            }

            fontTweet(L"Version 1.0").draw(560, 150, gray);
            fontTweet(L"made with Siv3D").draw(560, 200, gray);

            if (MouseL.down() && !menuRect.mouseOver())
            {
                menuDisplayed = false;
            }
        }
        else
        {
            if (menuCircle.leftClicked())
            {
                menuDisplayed = true;
            }
        }

        if (menuCircle.mouseOver())
        {
            menuCircle.draw(Color(230, 240, 250));
        }

        textureDown.drawAt(menuCircle.center, Color(170, 184, 194));

        Rect(0, 0, 30, 640).draw(Color(245, 248, 250));
        Rect(28, 0, 2, 640).draw(Color(230, 236, 240));

        Rect(810, 0, 30, 640).draw(Color(245, 248, 250));
        Rect(810, 0, 2, 640).draw(Color(230, 236, 240));

        Rect(30, 20, 780, 2).draw(Color(230, 236, 240));
        Rect(30, 580, 780, 2).draw(Color(230, 236, 240));
    }
}
```