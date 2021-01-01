Standard controls are controls which are implemented by defualt in the Fungal UI framework. Extra functionality and constrctor arguments are documented in the controls' respective header files.

* [button](https://github.com/userexit/Fungal-UI/blob/main/include/fui/controls/button.h) - utilizes the on_enter callback as a substitute to the on_click callback, present in more traditional UI frameworks.

* [buttonbox](https://github.com/userexit/Fungal-UI/blob/main/include/fui/controls/buttonbox.h) - contains standardized buttons such as "OK" or "Cancel". These are specified as flags in the `BUTTON_TYPE` enum.

* [checkbox](https://github.com/userexit/Fungal-UI/blob/main/include/fui/controls/checkbox.h) - gets a boolean input from the user.

* [multiselect](https://github.com/userexit/Fungal-UI/blob/main/include/fui/controls/multiselect.h) - gets multiple non-exclusive inputs from the user.

* [numselect](https://github.com/userexit/Fungal-UI/blob/main/include/fui/controls/numselect.h) - gets a numerical input from the user in a specified range through specified increments.

* [radioselect](https://github.com/userexit/Fungal-UI/blob/main/include/fui/controls/radioselect.h) - gets a choice of one option out of a set of options from the user.

* [textfield](https://github.com/userexit/Fungal-UI/blob/main/include/fui/controls/textfield.h) - gets text input from the user. These also have the added functionality of password input through the `hide` flag in the constructor or by using the `textfield::set_hidden` function.