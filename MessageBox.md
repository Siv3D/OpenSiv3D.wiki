# MessageBoxStyle
```cpp
enum class MessageBoxStyle
{
    Default,

    Info,

    Warning,
    
    Error,
    
    Question,
};
```

# MessageBoxButtons
```cpp
enum class MessageBoxButtons
{
    OK,

    OKCancel,

    YesNo,
};
```

# MessageBoxSelection
```cpp
enum class MessageBoxSelection
{
    OK,

    Cancel,

    Yes,

    No,

    None
};
```

# System::ShowMessageBox()
```cpp
MessageBoxSelection ShowMessageBox(
    const String& title,
    const String& text,
    MessageBoxStyle style,
    MessageBoxButtons buttons = MessageBoxButtons::OK
);

MessageBoxSelection ShowMessageBox(
    const String& title,
    const String& text,
    MessageBoxButtons buttons = MessageBoxButtons::OK
);

MessageBoxSelection ShowMessageBox(
    const String& text,
    MessageBoxStyle style,
    MessageBoxButtons buttons = MessageBoxButtons::OK
);

MessageBoxSelection ShowMessageBox(
    const String& text,
    MessageBoxButtons buttons = MessageBoxButtons::OK
);
```



