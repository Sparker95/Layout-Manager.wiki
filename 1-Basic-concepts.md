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