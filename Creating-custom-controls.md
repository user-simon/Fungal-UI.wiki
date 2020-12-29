It is recommended that you read through the [structure page](https://github.com/usercynical/Fungal-UI/wiki/Structure) first to get an idea of how the framework works internally.

## Classes

There are primarily three _classes_ of controls which can be inherited from:
1. `control` - a normal control with no extra functionality
2. `input_control` - type of control which has a retrievable and settable value, most often used for user input (e.g. `textfield`, `checkbox` et c.)
3. `container_control` - type of control which contains other controls (e.g. `page`, `radioselect` et c.)

A control can also inherit from any of the standard controls or from both the `input_control` and `container_control`.

The input control and container control are virtually inherited from control (the Diamond Problem), meaning their constructors have to be called seperately, depending on if their functionality is needed. 

Inheriting from `input_control` requires a template parameter, that is, the type of value the control should hold.

The control constructor has a special parameter, `bool embedded_title` which dictates if the title should be displayed above the control or embedded in it, such as is the case with for example the button.

## Two functions

A control requires the implementation of at least two functions to function properly.
1. `control::_handle_input` - recieves the key events and describes how the control should react to them
2. `control::_update_body` - should build the control body for rendering. This is done via the function `_body::add` which adds a line to the body or `_body::append` which appends a string to the last line in the body

The first describes how the control should respond to user input and the second describes how the body of the control should be drawn.

## Example
You can check any of the standard controls for implementation examples but here's a simplified version:

```cpp
// control which randomizes a boolean value when the user prompts it to
class randomizer : public input_control<bool>
{
protected:
    void _update_body() override;

public:
    randomizer(std::string name, std::string title) : control(name, title, true) {}

    bool _handle_input(key_event&) override;
};

// randomizer.cpp

void randomizer::_update_body()
{
    _body->add(title() + " value: " + std::string(m_value ? "True" : "False"));
}

bool randomizer::_handle_input(key_event& event)
{
    // only handle enter key presses
    if (event.code != VK_RETURN)
        return false;

    // randomize value
    m_value = rand() % 2;

    // indicate that the body of the control should update to reflect the new value
    return true;
}
```

<p align="center">
<img src="https://i.imgur.com/nlaAQcg.gif" width="60%">
</p>