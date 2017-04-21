<img alt="Breakout" src="https://github.com/Siv3D/Reference-JP/blob/master/resource/sample/Breakout/Breakout.gif" width="640" height="480">  

```cpp
# include <Siv3D.hpp>

void Main()
{
    const Size blockSize(40, 20);
    const double speed = 8.0;
    Circle ball(320, 400, 8);
    Vec2 ballSpeed(0, -speed);

    Array<Rect> blocks = Iota2D(Window::Width() / blockSize.x, 5).asArray().map(
        [=](Point p){ return Rect(p * blockSize, blockSize).moveBy(0, 60); });

    while (System::Update())
    {
        const Rect bar(Arg::center(Cursor::Pos().x, 420), 60, 10);
        ball.moveBy(ballSpeed);
        
        for (auto it = blocks.begin(); it != blocks.end(); ++it)
        {
            if (it->intersects(ball))
            {
                (it->bottom().intersects(ball) || it->top().intersects(ball) ? ballSpeed.y : ballSpeed.x) *= -1;
                blocks.erase(it);
                break;
            }
        }

        for (auto const& block : blocks)
        {
            block.stretched(-1).draw(HSV(block.y - 40));
        }

        if (ball.y < 0 && ballSpeed.y <  0)
        {
            ballSpeed.y *= -1;
        }

        if ((ball.x < 0 && ballSpeed.x < 0) || (Window::Width() < ball.x && ballSpeed.x > 0))
        {
            ballSpeed.x *= -1;
        }

        if (ballSpeed.y > 0 && bar.intersects(ball))
        {
            ballSpeed = Vec2((ball.x - bar.center().x) / 8, -ballSpeed.y).setLength(speed);
        }

        ball.draw();
        bar.draw();
    }
}
```