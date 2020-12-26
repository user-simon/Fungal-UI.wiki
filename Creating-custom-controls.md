It is recommended that you read through the [structure page](https://github.com/usercynical/Fungal-UI/wiki/Structure) first to get an idea of how the framework works internally.

## Classes

There are primarily three _classes_ of controls which can be inherited from:
1. Normal control - doesn't do anything special
2. Input control - has extra functionality for getting user input
3. Container control - has extra functionality for containing other controls

Which is not to say one cannot inherit from any of the standard controls should one want to.

The input control and container control are virtually inherited from control, meaning their constructor has to be called seperately, depending on if their functionality is needed. 

The control constructor has a special parameter, `bool embedded_title` which dictates if the title should be displayed above the control or embedded in it. An example of a control with an embedded title is the button.

## Two functions

A control requires the implementation of two functions to function properly.
1. `control::_handle_input`
2. `control::_update_body`

The first describes how the control should respond to user input and the second describes how the body of the control should be drawn.

## Example
You can check any of the standard controls for implementation examples but here's a simplified version:

```cpp
// randomizer.h

// control which randomizes a boolean value when the user prompts it to
class randomizer : public input_control<bool>
{
protected:
    void _update_body() override;

public:
    randomizer(std::string name, std::string title) : control(name title, true) {}

    bool _handle_event(key_event&) override;
}

// randomizer.cpp

void randomizer::_update_body()
{
    _body->add("Value: " + (m_value ? "True" : "False"));
}

bool _handle_event(key_event& event)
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