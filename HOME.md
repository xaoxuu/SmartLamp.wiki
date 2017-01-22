[![](https://github.com/TitanStudio/SmartLamp/raw/master/resources/icons/header.png)](https://xaoxuu.com/smartlamp)


> 一键设置情景模式、无极调光调色、定时关灯。 
>
> 智能家居可以变得如此简单。

[![](https://github.com/TitanStudio/SmartLamp/raw/master/resources/icons/button.png)](http://appstore.com)



## 产品概述

● 功能简介

> 界面使用最广泛的四页面设计，分别为：主页、情景、设备、发现。 
>
> 主页是核心功能，实现一键连接蓝牙灯、自由调节颜色、亮度、设置定时关灯等功能。 
>
> 情景页是保存用户设置的情景模式，可以根据使用场景不同快速切换至对应的工作模式。 
>
> 设备页可以管理多台蓝牙灯。 
>
> 发现页提供一些智能家居相关资讯。



● 适用平台

> iOS 8 ~10.2









## ATTitleBar

- 支持横向滑动切换tab，并具有点击涟漪效果。详见[@ATKit](https://cocoapods.org/pods/atkit)。
- titlebar是在app中广泛应用的一种tab设计。我写的这个小框架模仿Google的[Material Design](https://www.uplabs.com/)设计，涟漪效果代码由[@MaterialControls](https://cocoapods.org/pods/MaterialControls)框架改写。 
- 页面较多时采用类似tableview的懒加载模式，只加载需要显示的几页，减少内存占用，提高流畅度。



## ReactiveCocoa

- 本项目大量使用了[@ReactiveCocoa](https://cocoapods.org/pods/ReactiveCocoa)框架进行响应式编程，大幅简化代码、提高可读性。 
- RAC的订阅机制使得一对多传值有了新的选择，如蓝牙中心设备。 
- RAC的信号监听机制使得我更容易根据需要定制个性化控件。如带翻转、旋转效果的tabbar、带缩放和回弹效果的slider等，使app的界面栩栩如生。



## CBCentralManager

- CBCentralManager是蓝牙类app的核心，本项目在编写这部分代码时使用了链式语法进行封装，外界调用起来十分方便。



## ATCarouselView

- 轮播图也是在app中广泛存在的一种自定义控件，我将这部分代码封装至[@ATKit](https://cocoapods.org/pods/atkit)中，以Pods导入方式使用，便于维护和扩展，同时也使得本项目代码更加简洁。 
- 部分app的轮播图可以根据下方列表的滑动而改变高度或者添加蒙版效果，我目前实现了改变高度的功能。





## 此外，一些细节问题

- 启动动画与侧滑界面

  本项目并没有开启侧滑界面，但是在编写的时候留有接口。 

  启动图片与主窗体下层的一个视图的背景图片相同，在启动的时候主窗体在屏幕右侧，以动画形式向左覆盖住图片。



- UINavigationBar和UITabBar的分割线

  如果需要自定义这两个bar，一般会把系统自带的一条分割线移除掉。 

  在模拟器中运行程序，观察层级结构，在执行Layout的时候移除掉对应层级的一个UIImageView。



- UITabBar中间自定义按钮

  在系统TabBar执行Layout的时候，重新排布原来的四个按钮，调整其大小和位置，然后新建一个按钮放在中间。


