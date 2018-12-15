# Bi4wms_Homekit车库门控制器使用说明
# 通俗讲：3个自锁按键，两个继电器自锁输出，对应开导通和关导通，停是两个都不通，并且支持开、关到位检测遇阻停止

***
## 一）模块功能简介

### 1）物理按键输入3个： 开门、关门、停止、按键低电平1秒以上(可定制)作用，在homekit中反馈联动；
### 2）输入检测3个：开门到位，关门到位，遇阻停止，低电平有效，homekit中联动反馈；
### 3）输出继电器两路：开门继电器，关门继电器,homekitl中联动反馈；
### 4）输入信号为5V电平(控制本身可以提供)；
### 5）系统配置键2个：恢复出厂配置键(用于清空设置，重新加入局域网及homekit配对)，控制器复位重启按键；
### 6）控制器供电方式：5V直流 或者 110V/220V交流；
### 7）输入输出接口与主控制系统完全隔离。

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

### 板子下方接口，从左到右
#### 5VISO:输入输出隔离5V电源
#### GISO：输入输出隔离地
#### GISO：输入输出隔离地
#### OPEN: 开门按键
#### CLOSE:关门按键
#### STOP: 停止按键
#### O-D:  开门到位检测
#### C-D:  关门到位检测
#### OB-D: 遇阻检测
#### NO1:  关门继电器常开端
#### COM1: 关门继电器公共端
#### NO2:  开门继电器常开端
#### COM2: 开门继电器公共端


***
## 五）模块使用设置

### 1）按照图纸连接，检查确认后再上电

### 2）苹果手机打开网络连接设置，选择找到设备(Garage Door Opener xx xx xx)，然后等待弹出的网页，选择你的局域网连接，到苹果家庭应用软件中，选择添加设备；

### 3）输入对应的配对码123-54-789，直至提醒增加附件，到添加完成。

### 4）开始使用。ENJOY

## 六）交流沟通
QQ群：397560685  ，同时提供根据本控制器定制的RevanCore车库门控制固件
