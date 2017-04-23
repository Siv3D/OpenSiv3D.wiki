## The smallest Siv3D code
✅ No window  
✅ Exits immediately  
```cpp
# include <Siv3D.hpp>

void Main()
{

}
```

## Running a main loop
✅ `while (System::Update())` keeps looping until the window is closed or Esc key is pressed  
✅ A window appears  
✅ The main loop runs at 60 FPS (frames per second)  

メインループ while (System::Update()) を書くと、ウィンドウが閉じられる か、Esc キーが押される までアプリケーションが実行され続けます。

```cpp
# include <Siv3D.hpp>

void Main()
{
    while (System::Update())
    {

    }
}
```

## Writes to the console output window
✅ `Log <<` prints some text to the console output window of your IDE 
```cpp
# include <Siv3D.hpp>

void Main()
{
    Log << L"Hello, Siv3D!";

    Log << L"1 + 1 = " << (1 + 1);

    Log << Vec2(12.3, 45.6);

    Log << Rect(100, 200, 500, 300);

    Log << DateTime::Now();

    Log << Range(1, 10);

    while (System::Update())
    {

    }
}
```
<blockquote>
Hello, Siv3D!<br>
1 + 1 = 2<br>
(12.3,45.6)<br>
(100,200,500,300)<br>
2017/4/23 15:30:14<br>
{1,2,3,4,5,6,7,8,9,10}<br>
</blockquote>
