### Welcome to the MeiWidgetView wiki!

欢迎发邮件或者提issue。

## v0.1.2版本新增了什么控件

-  v0.1.2版本新增了直播间点赞控件

## v0.1.0 v0.1.1版本新增了什么控件

- v0.1.0新增爱心玫瑰控件
- v0.1.1新增浮动粒子控件

### 浮动粒子新增了如下属性

- firefly_num 浮点粒子数量
- firefly_max_radius 浮点粒子的最大半径
- firefly_move_rate 浮点粒子的移动速率

## v0.0.9版本有哪些重大变化

### 1、优化头条小视频拖拽控件

- 新增mei_restoration_ratio恢复系数等xml属性
- 新增onReleaseDrag，onCompleteAnimation回调接口方法

### 2、新增摩拜贴纸动画控件

控件基于jbox2d，重力传感器实现

## v0.0.8版本优化了什么控件？

重点优化了小视频拖拽控件

### 1、优化了哪些内容？

-  viewpager左右滑动冲突
-  子控件消费事件，遍历整个父控件树
-  优化消失平移动画异常（setX方法替换成setTranslationX方法）

## v0.0.7版本新增了什么控件？

新增了仿头条小视频拖拽控件（VideoDragRelativeLayout）

### 1、特性

-  随触摸移动相应的平移缩放
-  支持子控件消费事件
-  转场或自带的关闭动画

### 2、优化

-  平移，缩放的参数做了相应的调整，防止拖拽过程中视频（图片）变形

## v0.0.6版本新增了什么控件？

新增了仿百度浏览器图片拖拽控件（PhotoDragRelativeLayout）

### 1、特性

-  手指拖动背景渐隐
-  配置临界值恢复或关闭动画
-  支持委托方式扩展线性布局、帧布局以及约束布局等

## v0.0.5版本修复JitPack下拉代码失败

## v0.0.1~v0.0.4新增了哪些控件？

### 1、控件

-  文字路径（MeiTextPathView）
-  弹跳小球（BounceBallView）
-  扩散圆（主题切换）（MeiRippleView）
-  酷炫的路径（MeiLinePathView）
-  MEI-图片滚动视差控件（MeiScrollParallaxView）
-  MEI-直播间送爱心（MeiHeartView）
-  Mei-selector控件集（Radius系列）

