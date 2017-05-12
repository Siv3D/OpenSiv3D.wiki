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
The style of the message box.
<dl>
  <dt>Default</dt>
  <dd></dd>
  <dt>Info</dt>
  <dd></dd>
  <dt>Warning</dt>
  <dd></dd>
  <dt>Error</dt>
  <dd></dd>
  <dt>Question</dt>
  <dd></dd>
</dl>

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



