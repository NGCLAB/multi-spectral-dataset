## Calibration Data

> The data is licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): free for non-commercial use with citation; commercial use requires a separate license. See [License](README.md#license).

[Download link（Baidu Pan）](https://pan.baidu.com/s/1DSh0r_CxN8FoRVxf-V5uUg)(pyue)

[Download link (Google Drive)](https://drive.google.com/drive/folders/1SfSF41MrJh7cKeeh61qrQMLVDtbV3iuQ?usp=sharing)

## Calibration files

[Download link（Baidu Pan）](https://pan.baidu.com/s/1t1ViINDmI8Mv3KVICzXNRQ)(r8vq)

[Download link (Google Drive)](https://drive.google.com/drive/folders/1S9shyW0WFQfJXNxqcogNuur8WhuqQpOI?usp=sharing)


## Multi-spectral calibration board

A unique chessboard with the surface made of different materials can provide distinctive textures in both spectra (square size: 8 cm).

<div align="center">
<img src="images/ms_calb_board.png" width="500" />
</div>

## Chessboard for Kinect2 calibration

The board provides distinctive squares for both cameras. Because of the active light, a huge contrast between the board and the background is presented in the NIR image.

<div align="center">
<img src="images/kinect_calib.png" width="300" />
</div>


### Registration results of Kinect2

The yellow box shows the area with wrong depth values. The area in the red box is the edge of the object, which has more significant uncertainty for Kinect2 since the depth changes a lot. Under uncalibrated parameters, the yellow and red boxes show a wrong texture mapping. After calibration, the color and depth data of the object edges are well matched.

<div align="center">
<img src="images/kinect_regist.png" width="450" />
</div>

## Motion capture system from OptiTrack

There are four motion capture cameras to track the 3D position of passive reflective markers. The system requires calibration using the wand.

<div align="center">
<img src="images/mcs_calib.png" width="450" />
</div>

