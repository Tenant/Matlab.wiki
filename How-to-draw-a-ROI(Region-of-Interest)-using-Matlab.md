# How to draw a ROI(Region of Interest) using Matlab
# 如何用Matlab绘制ROI


## 代码

`load mask % 示例数据`

`for ii=1:320`

`imshow(mask{ii})`

`P=regionprops(mask{ii});`

`rectangle('Position', P.BoundingBox, 'EdgeColor', 'r')`

`rectangle('Position', P.BoundingBox+5, 'EdgeColor', 'b')`

`pause(0.2)`