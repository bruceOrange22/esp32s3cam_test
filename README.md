# esp32s3cam_test

esp32s3相机功能测试，基于果云的ESP32S3CAM开发板。共有两个测试版本

## CameraWebServer

来源于arduino的最新测试程序[arduino-esp32/libraries/ESP32/examples/Camera/CameraWebServer at master · espressif/arduino-esp32 · GitHub](https://github.com/espressif/arduino-esp32/tree/master/libraries/ESP32/examples/Camera/CameraWebServer)

连接现有的WIFI或者连接失败，手机或者电脑连接上其热点后，能正常通过网页配置相机参数，查看不同分辨率的成像效果。分区表还是使用的4M的，使用的话还是得优化才行，调通demo是够了。 

配置如下：
![c39ac1b8-02b6-4122-86e7-371d6de18fad](./images/c39ac1b8-02b6-4122-86e7-371d6de18fad.png)

需要注意2点：

![c6039382-e29d-40cb-8521-3bec5ba0ea3b](./images/c6039382-e29d-40cb-8521-3bec5ba0ea3b.png)

## video_stream_server

来源于[esp-iot-solution/examples/camera/video_stream_server at master · espressif/esp-iot-solution · GitHub](https://github.com/espressif/esp-iot-solution/tree/master/examples/camera/video_stream_server) 是espidf框架下的相机测试程序。

将整个项目下载下来，然后用VSCODE打开`esp-iot-solution\examples\camera\video_stream_server`这个文件夹,打开SDK配置，

修改对应的摄像头PIN值：
![e26a2bb0-abec-4374-beed-4d88a5f8c0d5](./images/e26a2bb0-abec-4374-beed-4d88a5f8c0d5.png)

单独编译video_stream_server还不行，因为涉及到一些整体的项目，没法独自编译。

我这里放上这个文件夹，仅仅是为了方便一眼就知道是哪个项目。

需要注意一下，画质的问题后续还需要优化
