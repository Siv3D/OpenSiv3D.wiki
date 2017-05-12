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
<dl>
  <dt>OK</dt>
  <dd></dd>
  <dt>OKCancel</dt>
  <dd></dd>
  <dt>YesNo</dt>
  <dd></dd>
</dl>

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
<dl>
  <dt>OK</dt>
  <dd></dd>
  <dt>Cancel</dt>
  <dd></dd>
  <dt>Yes</dt>
  <dd></dd>
  <dt>No</dt>
  <dd></dd>
  <dt>None</dt>
  <dd></dd>
</dl>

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
Displays a modal message box.
### Parameters
<dl>
  <dt>title</dt>
  <dd>The title of the message box.</dd>
  <dt>text</dt>
  <dd>The message to be displayed.</dd>
  <dt>style</dt>
  <dd>The style of the message box.</dd>
  <dt>buttons</dt>
  <dd>The buttons displayed in the message box.</dd>
</dl>

### Return value



