
# 一、绘制原理

**【参考】**

https://segmentfault.com/a/1190000038827450

https://www.jianshu.com/p/866dad2d2c81

https://skia.org/


## 1、Android、iOS、flutter UI框架

![image](https://user-images.githubusercontent.com/2321886/202072403-86706750-36af-4b7f-8ce9-161514226eba.png)

## 2、Skia介绍

**【skia.org官网介绍 https://skia.org/about/】**

Skia is an open source 2D graphics library which provides common APIs that work across a variety of hardware and software platforms. It serves as the graphics engine for Google Chrome and ChromeOS, Android, Flutter, and many other products. 

Skia is sponsored and managed by Google, but is available for use by anyone under the BSD Free Software License. While engineering of the core components is done by the Skia development team, we consider contributions from any source.

**用户谷歌翻译一下：**

Skia 是一个开源 2D 图形库，它提供适用于各种硬件和软件平台的通用 API。 它作为 Google Chrome 和 ChromeOS、Android、Flutter 和许多其他产品的图形引擎。

Skia 由 Google 赞助和管理，但任何人都可以在 BSD 自由软件许可下使用。 虽然核心组件的工程由 Skia 开发团队完成，但我们会考虑来自任何来源的贡献。

**【具体介绍和特性】**

Skia 是一个开源 2D 图形库，它提供适用于各种硬件和软件平台的通用 API。 它作为 Google Chrome 和 ChromeOS、Android、Flutter 和许多其他产品的图形引擎。

Skia 是一款用 C++ 开发的、性能彪悍的 2D 图像绘制引擎，其前身是一个向量绘图软件。2005 年被 Google 公司收购后，因为其出色的绘制表现被广泛应用在 Chrome 和 Android 等核心产品上。Skia 在图形转换、文字渲染、位图渲染方面都表现卓越，并提供了开发者友好的 API。

目前，Skia 已然是 Android 官方的图像渲染引擎了，因此 Flutter Android SDK 无需内嵌 Skia 引擎就可以获得天然的 Skia 支持；而对于 iOS 平台来说，由于 Skia 是跨平台的，因此它作为 Flutter iOS 渲染引擎被嵌入到 Flutter 的 iOS SDK 中，替代了 iOS 闭源的 Core Graphics/Core Animation/Core Text （也就是图中的高级图像库），这也正是 Flutter iOS SDK 打包的 App 包体积比 Android 要大一些的原因。

底层渲染能力统一了，上层开发接口和功能体验也就随即统一了，开发者再也不用操心平台相关的渲染特性了。也就是说，Skia 保证了同一套代码调用在 Android 和 iOS 平台上的渲染效果是完全一致的。

### （1）Skia框架

![image](https://user-images.githubusercontent.com/2321886/202073221-de525cbf-4eb5-4c76-8866-2f3a30e68a97.png)

### （2）Skia渲染层次

![image](https://user-images.githubusercontent.com/2321886/202073378-caf6f1b1-cb46-4f1b-9dd8-63209113947e.png)

### （3）Skia CPU渲染原理图

![image](https://user-images.githubusercontent.com/2321886/202073533-f4c395f6-f3e5-48c7-92c1-02293824d05e.png)

### （4）Skia GPU渲染原理图

![image](https://user-images.githubusercontent.com/2321886/202073603-03250c2d-e78a-41ae-8881-22a0fd1fa0b6.png)

**GPU的并行运算能力强，目前大部分移动设备都采用的是GPU渲染。**

**skia GPU渲染流程如下：**

1）发起绘图，先调用SKCanvas的绘图函数drawRect，传入左上角和右下角顶点坐标。

2）调用GPU设备的绘图函数SKGPUDevice::drawRect。

3）采用命令模式，将GPU绘图操作封装成类GrOpsTask的实例。

4）根据软硬件平台的不同选用不同的底层API


### （5）skia点阵字体绘制原理

####a、文字绘制流程如下:

![image](https://user-images.githubusercontent.com/2321886/202075443-df1c66ec-a7d8-4951-a6a6-c3c93d16153a.png)

####b、矢量字体绘制原理:

![image](https://user-images.githubusercontent.com/2321886/202075508-c8394606-61ad-43fc-a795-2dcae19aca5a.png)

### （5）skia图片绘制原理

![image](https://user-images.githubusercontent.com/2321886/202075753-c1308bb6-c2a4-4ffe-ba44-ac16d9ac337d.png)


####a、Skia压缩格式图片绘制原理

![image](https://user-images.githubusercontent.com/2321886/202075820-a97b795d-5096-404f-ac54-c3658498a557.png)

####b、Skia支持的压缩格式图片如下


格式 | 优点 | 缺点 | 场景 | 依赖解码库
-- | -- | -- | -- | --
gif | 文件小，支持动画、透明，无兼容性问题 | 只支持种颜色，且透明度只有1位，有白边和锯齿 | 简单的动图 | libgifcodec
jpg | 支持位真彩色，压缩率高 | 有损压缩，不支持透明通道 | 色彩丰富的图片 | libjpeg-turbo
png | 无损压缩，支持透明，简单图片尺寸小 | 不支持动画，压缩率低 | logo/icon/透明图 | libpng
webp | 比jpeg压缩率更高，支持有损和无损压缩，支持动画、透明通道 | 谷歌自研格式，部分平台不支持。 | 支持有损和无损压缩格式，支持动画 | libwebp



## 3、与原生、RN的对比

![image](https://user-images.githubusercontent.com/2321886/202074755-0833702a-ed8e-434b-b751-3ae0c61fb898.png)




