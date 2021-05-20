# Basic concepts

**Layout** is the key component which performs all the sizing operations. Layout has **cells**, and each cell might have **content** assigned to it. You can assign a control (`ctrlCreate`) or another layout as content of a cell.

# Layout functionality

- Horisontal and vertical positioning and sizing rules work similar.
- The text of cells in the pictures illustrates functionality of macros defined in this file: [LM/public.hpp](https://github.com/Sparker95/Layout-Manager/blob/master/LM/public.hpp) .

## Column and row size
Types:
- Absolute size - fixed size, uses absolute UI coordinates.
- Relative size - elements have size proportional to the weight of each element. For instance, relative sizes 1, 1, 1 produce equal elements. 1, 1, 2 produce two equal elements and third element which is twice bigger than the other two.

![Column size](https://raw.githubusercontent.com/Sparker95/Layout-Manager/master/docs/columnSizes.png)

## Content size
Types:
- Absolute size - fixed size, uses absolute UI coordinates.
- Relative size - element size is scaled according to the parent cell size minus margins. `1` corresponds to full cell size, `0.5` is half size.

![Content size](https://raw.githubusercontent.com/Sparker95/Layout-Manager/master/docs/contentSizes.png)

## Content position
Types:
- Relative position - defines the position of content center relative to the parent cell minus margins. `0.5` corresponds to center.
- Snap center - aligns center of the content to the center of the cell.
- Snap left/right/top/bottom/max/min - aligns the border of the content to the according margin.

![Content pos](https://raw.githubusercontent.com/Sparker95/Layout-Manager/master/docs/contentPos.png)

## Content margins

Margins are subtracted from cell borders. Margins are specified in absolute UI units. Margins are included into content size and position calculations. In all previous pictures we had zero margins. In the picture below X and Y margins are same.

![Margins](https://raw.githubusercontent.com/Sparker95/Layout-Manager/master/docs/margins.png)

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