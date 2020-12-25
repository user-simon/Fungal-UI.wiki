_The code in this example can be found in [demo.cpp](https://github.com/usercynical/Fungal-UI/blob/main/demo/main.cpp)_

## Basic usage

***

The simplest Fungal UI application possible consists of just 2 lines:

```cpp
// initializes variables and the console environment
ui.init();

// starts drawing and listening for events
ui.exec();
```

### Adding controls

All controls require at minimum a name, which is used internally to identify and retrieve controls and must be unique for each control object. Most standard controls also require a title which is displayed either above or inside the control body.

Controls are added to the ui either by calling `ui::add` or by utilizing the synonymous << operator with a pointer to a control object. However, having added a control to the ui does not necessitate that the control with be displayed. To display controls, you have to first call the `ui::display` function, supplying either a pointer or the name of the control.

Let's add a button to the ui. Buttons require a name, a title and optionally you can supply a callback which we'll explicitly set to NULL and get back to later.

```cpp
// initializes variables and the console environment
ui.init();

// create a button and add it to the ui
ui << new button("button_name", "Press me", NULL);

// display button
ui.display("button_name");

// starts drawing and listening for events
ui.exec();
```

### Pages

A page is a control which is used to display a number of different controls and also to provide basic formatting, layout, and navigation functionality. Pages are also responsible for scrolling internally when the controls go out of bounds of the console.
