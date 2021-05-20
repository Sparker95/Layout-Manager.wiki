# How to use the code

- Copy the `LM` folder to your project root.
- Add CfgFunctions entries just like in [description.ext](https://github.com/Sparker95/Layout-Manager/blob/master/description.ext)
- `#include` the `LM\public.hpp` file which contains all the public macros you need to use.

# Function overview

- `LM_fnc_createGridLayout` creates the layout:
`layout = [_nColumns, _nRows, _display, _parentCtrlGroup, _enableBackground] call LM_fnc_createGridLayout;`

- `LM_fnc_setBackgroundColor` sets the background color of the layout. Only works if _enableBackground was enabled in createGridLayout call.

- `LM_fnc_setRowSize`, `LM_fnc_setColSize` set row height and column width.

- `LM_fnc_setContentPos`, `LM_fnc_setContentSize`, `LM_fnc_setContentMargins` set position, size and margins of content within specified cell.

- `LM_fnc_setAllContentPos`, `LM_fnc_setAllContentSize`, `LM_fnc_setAllContentMargins` do the same but for all cells in the layout.

- `LM_fnc_setPosAndSize` sets position and size of the layout. You should only use it on the top-most layout.

- `LM_fnc_setContent` assigns a control or another layout as content of a cell.

- `LM_fnc_commit` must be called on top-most layout to calculate all sizes and positions of controls. You should do it only once, after you have set all the properties you wanted.

- `LM_fnc_drawGrid` and `LM_fnc_clearGrid` draws and clears the grid (like on the example screenshots) for debugging purposes.

- `LM_fnc_deleteLayout` deletes all child layouts and controls. Call it if you don't need your controls any more.