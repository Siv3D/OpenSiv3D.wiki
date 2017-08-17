```cpp
# include <Siv3D.hpp>
# include <HamFramework.hpp>

void Main()
{
    Graphics::SetBackground(Palette::Darkgreen);

    const PlayingCard::Pack pack(100, Palette::Red);
    const Array<PlayingCard::Card> cards = PlayingCard::CreateDeck();

    auto deck = cards.shuffled().take(5);

    while (System::Update())
    {
        if (MouseL.down())
        {
            deck = cards.shuffled().take(5);
        }

        for (size_t i : step(deck.size()))
        {
            pack(deck[i]).drawAt(80 + i * 120, 240);
        }
    }
}
```