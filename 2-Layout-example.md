# Example walkthrough

Here I will explain how the code from [this example](https://github.com/Sparker95/Layout-Manager/blob/master/tests/example.sqf) works.

As a result we will have this layout:

![example](https://raw.githubusercontent.com/Sparker95/Layout-Manager/master/docs/example.png)

You can run `call compile preprocessfilelinenumbers "tests\example.sqf";` in your debug console to run the example code.

1. We create the topmost layout, which has three rows and one column. LM_fnc_createGridLayout returns the handle to our layout.

```
layout = [1, 3, _dlg, controlNull, true] call LM_fnc_createGridLayout;
```

2. We set fixed height for rows 0 (top bar) and 2 (bottom bar). The remaining central row has SIZE_REL(1) by default, which means that it will scale accordingly.

```
// Set top and bottom row heights to fixed value
// Central row has automatic height by default
[layout, 0, SIZE_ABS(0.05)] call LM_fnc_setRowSize;
[layout, 2, SIZE_ABS(0.08)] call LM_fnc_setRowSize;
```

3. We create a static control for the top bar and assign it as content of cell [0,0] of `layout`.
```
// Create a control and assign it to the top bar cell
private _staticTop = ["Top bar text", _dlg, "RscText"] call _createControl;
[layout, 0, 0, _staticTop] call LM_fnc_setContent; // Register the top static

// Set size and position of topmost layout
[layout, [0, 0, 1, 1]] call LM_fnc_setPosAndSize;
```

4. The central elements divides the central row into two parts vertically. It's a layout with two columns and one row. We also set margins for the child cells of central layout.
```
private _central = [2, 1, _dlg, controlNull] call LM_fnc_createGridLayout;

[_central, 0, SIZE_REL(1)] call LM_fnc_setColSize;
[_central, 1, SIZE_REL(3)] call LM_fnc_setColSize; // 2nd col is 2x wider
[_central, _marginx, _marginy] call LM_fnc_setAllContentMargins;
[layout, 0, 1, _central] call LM_fnc_setContent; // Register the central part
```

5. We assign a listbox to the left part of central layout.
```
private _lb = ["", _dlg, "RscListBox"] call _createControl;
for "_i" from 0 to 30 do {
    _lb lbAdd (format ["Item %1", _i]);
};
[_central, 0, 0, _lb] call LM_fnc_setContent; // Register listbox
```

6. The right part of central layout is a static box, nothing interesting.

7. The bottom layout has two columns with buttons in the middle of each cell. Buttons have fixed horizontal size and are set to occupy all vertical size. Also note the margins.
```
private _bottomBar = [2, 1, _dlg, controlNull] call LM_fnc_createGridLayout;
[layout, 0, 2, _bottomBar] call LM_fnc_setContent; // Register the bottom bar
[_bottomBar, SIZE_ABS(0.16), SIZE_REL(1)] call LM_fnc_setAllContentSize;
[_bottomBar, _marginx, _marginy] call LM_fnc_setAllContentMargins;  // Set margins

private _buttonLeft = ["Button Left", _dlg, "RscButton"] call _createControl;
private _buttonRight = ["Button Right", _dlg, "RscButton"] call _createControl;
[_bottomBar, 0, 0, _buttonLeft] call LM_fnc_setContent;     // Register buttons
[_bottomBar, 1, 0, _buttonRight] call LM_fnc_setContent;
```

8. Finally we set the size of topmost layout, commit it, and perform debug drawing.
```
// Set size and position of topmost layout
[layout, [0, 0, 1, 1]] call LM_fnc_setPosAndSize;
// Commit everything, it will rescale the layout and its child contents
[layout] call LM_fnc_commit;

[layout, false] call LM_fnc_drawGrid;
[_central, false] call LM_fnc_drawGrid;
[_bottomBar, false] call LM_fnc_drawGrid;
```
9. That's it! The GUI without the debugging grids looks like this:

![GuiNoGrid](https://raw.githubusercontent.com/Sparker95/Layout-Manager/master/docs/exampleNoGrid.png)