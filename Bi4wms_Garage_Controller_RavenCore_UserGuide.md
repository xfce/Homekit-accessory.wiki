***
**重要提示：目前已经支持OTA升级，默认发出的控制器已经设置好，后续RavenCore更新，我会在https://github.com/xfce/bi4wms 同步更新，用户只需要将firmware update功能打开即可。**


## 一）简要说明

根据Bi4wms_Garage_Controller的硬件对RavenCore车库门控制器的固件进行全面定制，完全保留使用了RavenCore的车库门控制器功能

### 1）开门、关门到位检测NPN NO类型传感器；
### 2）开关门信号输出，250mS导通脉冲；
### 3）系统配置键2个：恢复出厂配置键(用于清空设置，重新加入局域网及homekit配对)，控制器复位重启按键；
### 4）控制器供电方式：5V直流 或者 110V/220V交流；
### 5）输入输出接口与主控制系统完全隔离。

通俗讲：比如，按一下是开， 再按一下就是关，然后开，关，无限循环 或者有停止，按一下 开，再一下停，再一下关，然后无限循环


***
## 二）模块3D图

![](https://github.com/xfce/Homekit-accessory/raw/master/img/garage_opener/bi4wms_garage_opener_3d.jpg)

***
## 三）实物展示

![](https://github.com/xfce/Homekit-accessory/raw/master/img/garage_opener/garage_PCBA.jpg)

![](https://github.com/xfce/Homekit-accessory/raw/master/img/garage_opener/garage_PCBA_with_case.jpg)

![](https://github.com/xfce/Homekit-accessory/raw/master/img/garage_opener/garage_PCBA_with_case2.jpg)

![](https://github.com/xfce/Homekit-accessory/raw/master/img/garage_opener/garage_PCBA_with_case3.jpg)

***
## 四）接口说明

![](https://github.com/xfce/Homekit-accessory/raw/master/img/garage_opener/bi4wms_garage_opener_3d.jpg)


### 板子上方接口，从左到右
#### L,N,PE: 110V/220V 交流供电
#### GND,5V: 5V 直流供电
#### Reconfig按键：长按5秒以上，恢复出厂设置，即重新加入局域网，进行homekit配对
#### Reset按键：系统复位

RavenCore接线说明

![](https://github.com/xfce/Homekit-accessory/raw/master/img/garage_opener/bi4wmsRavenCore_garage_wire1.png)

***
## 五）模块使用设置

### 1）按照图纸连接，检查确认后再上电

### 2）苹果手机打开网络连接设置，选择找到设备，然后等待弹出的网页，选择你的局域网连接，到苹果家庭应用软件中，选择添加设备；

### 3）输入对应的配对码123-54-789，直至提醒增加附件，到添加完成。

建议使用eve，设置界面如下
![](https://github.com/xfce/Homekit-accessory/raw/master/img/garage_opener/bi4wmsRavenCore_garage_eve_setting.jpg)

## 六）交流沟通

QQ群：397560685 