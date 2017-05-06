```cpp
# include <Siv3D.hpp>
# include <HamFramework.hpp>

void Main()
{
    Rx::CursorPosStream cps;
    cps
        .distinctUntilChanged() // 値が変化したときだけ
        .subscribe(Log);
    cps
        .delay(600ms) // 600ms 遅らせる
        .filter([](Point p) { return p.x < 320; }) // 条件を満たすとき
        .subscribe([](Point p) { Circle(p, 50).draw(Palette::Blue); });
    cps
        .delay(400ms) // 400ms 遅らせる
        .subscribe([](Point p) { Circle(p, 40).draw(Palette::Green); });
    cps
        .delay(200ms) // 200ms 遅らせる
        .subscribe([](Point p) { Circle(p, 30).draw(Palette::Red); });
    cps
        .subscribe([](Point p) { Circle(p, 20).draw(Palette::White); });

    while (System::Update())
    {
        cps.update();
    }
}
```
