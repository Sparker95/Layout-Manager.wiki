# Basic concepts

**Layout** is the key component which performs all the sizing operations. Layout has **cells**, and each cell might have **content** assigned to it. You can assign a control (`ctrlCreate`) or another layout as content of a cell.

# Function overview

`LM_fnc_createGridLayout` creates the layout:
`layout = [_nColumns, _nRows, _display] call LM_fnc_createGridLayout;`

`LM_fnc_setRowSize`, `LM_fnc_setColSize` set row height and column width.

`LM_fnc_setContentPos`, `LM_fnc_setContentSize`, `LM_fnc_setContentMargins` set position, size and margins of content within specified cell.

`LM_fnc_setAllContentPos`, `LM_fnc_setAllContentSize`, `LM_fnc_setAllContentMargins` do the same but for all cells in the layout.


