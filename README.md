# JavascriptUI
A Javascript UI with the ability to save the state of the UI. It is very extensible and requires no extra libraries. elements can be linked together in a template to create complex elements. Check the included index.html as an example and how the UI elements can be used.

 - Text
 - Number
 - Checkbox
 - Selction
 - Button
 - Dialog
 - Template
 - Numeric table
   - Multi select and edit
   - Copy and paste compatible with excel
   - Paste special options
   - Equal, Add, Multiply table modification
   - Single Axis and Dual Axis
   - Resizeable
   - Interpolation
   - Smoothing along X, Y or both axes
   - Live Value Tracking point
 - Editable 3D Graph
 - Editable 2D Graph

Select at least three numeric cells in a row or column and use **Smooth X**
or **Smooth Y**. Each interior cell keeps half its value and takes a quarter
from each selected neighbour. For example, `0, 8, 0` becomes `0, 4, 0`.
Endpoints stay fixed for each pass. **Smooth XY** runs X then Y. You can
also smooth an editable axis selection. Set `smoothEnabled: false` on a
table to hide these controls.

![image](https://user-images.githubusercontent.com/1595263/157198529-4f214c29-6376-491c-a5f6-5974b87a87c9.png)



