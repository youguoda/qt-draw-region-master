# QtDrawRegion - Qt图像ROI绘制工具

## 项目介绍

**QtDrawRegion** 是一个基于Qt框架开发的专业图像ROI（Region of Interest，感兴趣区域）绘制工具。该项目提供了完整的图像显示、缩放、ROI绘制和编辑功能，特别适用于机器视觉、图像处理和工业检测等应用场景。

### 核心特性

- 🖼️ **图像显示与操作**
  - 支持多种图像格式（PNG、BMP、JPG）
  - 自适应缩放和最佳适配显示
  - 鼠标滚轮缩放，双击恢复最佳状态
  - 拖拽平移图像
  - 实时显示鼠标位置坐标和灰度值

- 🎯 **丰富的ROI绘制工具**
  - 矩形（Rectangle）
  - 旋转矩形（Rotated Rectangle）
  - 圆形（Circle）
  - 旋转椭圆（Rotated Ellipse）
  - 同心圆（Concentric Circle）
  - 饼图（Pie）
  - 多边形（Polygon）
  - 圆端矩形（Round End Rectangle）
  - 圆角矩形（Rounded Rectangle）
  - 直线（Line）
  - 卡尺工具（Caliper）
  - 锚点（Anchor Point）

- ⚙️ **高级功能**
  - ROI实时编辑和拖拽调整
  - 控制点可视化编辑
  - 缩放时ROI线条粗细保持不变
  - 支持ROI的选中、移动、旋转操作
  - 右键菜单支持保存原图和截图
  - 纯Qt实现，无第三方依赖

## 项目截图

![功能演示1](https://gitee.com/falion/qt-draw-region/raw/master/imgs/1.PNG)
![功能演示2](https://gitee.com/falion/qt-draw-region/raw/master/imgs/2.PNG)
![功能演示3](https://gitee.com/falion/qt-draw-region/raw/master/imgs/3.PNG)

## 技术架构

### 核心模块设计

```
QtDrawRegion/
├── 主界面模块 (MainView)
│   ├── 工具按钮区域
│   └── 图像显示区域
├── 图像显示模块 (QGView)
│   ├── 图像渲染和缩放
│   ├── 鼠标事件处理
│   └── ROI管理
├── 场景管理模块 (QGScene)
│   └── 图形项管理和缩放同步
├── ROI基类模块 (BaseItem)
│   ├── 通用ROI属性和行为
│   └── 各种具体ROI实现
├── 控制点模块 (ControlItem)
│   └── ROI编辑控制点
└── 数据类型定义 (DefineDataType)
    └── 各种几何图形数据结构
```

### 类继承关系

```cpp
BaseItem (抽象基类)
├── RectangleItem (矩形)
├── RectangleRItem (旋转矩形)
├── CircleItem (圆形)
├── EllipseItem (旋转椭圆)
├── ConcentricCircleItem (同心圆)
├── PieItem (饼图)
├── PolygonItem (多边形)
├── RoundRectangle1Item (圆端矩形)
├── LineItem (直线)
├── Caliper (卡尺)
└── PointItem (锚点)
```

## 环境要求

- **Qt版本**: Qt 5.15.2 或 Qt 6.3.2+
- **编译器**: MinGW 64-bit 或 MSVC
- **操作系统**: Windows (主要测试平台)
- **依赖库**: 
  - Qt Core
  - Qt GUI
  - Qt Widgets
  - Qt OpenGL
  - Qt Concurrent

## 编译与运行

### 使用Qt Creator

1. 打开Qt Creator
2. 选择 "打开项目" 并选择 `QtDrawRegion.pro` 文件
3. 配置编译套件（推荐MinGW 64-bit）
4. 点击 "构建" 按钮编译项目
5. 点击 "运行" 按钮启动应用程序

### 使用命令行

```bash
# 生成Makefile
qmake QtDrawRegion.pro

# 编译项目
make

# 运行程序
./QtDrawRegion.exe
```

## 使用说明

### 基本操作

1. **加载图像**: 点击 "打开图片" 按钮选择图像文件
2. **图像操作**:
   - 鼠标滚轮：缩放图像
   - 双击：恢复最佳适配
   - 左键拖拽：平移图像
3. **绘制ROI**: 点击左侧工具栏对应按钮创建ROI
4. **编辑ROI**: 
   - 点击ROI选中并显示控制点
   - 拖拽控制点调整ROI形状和大小
   - 拖拽中心点移动ROI位置
5. **清空ROI**: 点击 "清空" 按钮删除所有ROI

### 高级功能

- **坐标和灰度显示**: 鼠标移动时实时显示当前位置的坐标和灰度值
- **右键菜单**: 在图像区域右键可选择保存原图或保存截图
- **缩放适配**: ROI线条粗细在缩放时保持视觉一致性

## 项目实现详解

### 1. 整体架构设计

项目采用经典的MVC架构模式，通过Qt的Graphics View Framework实现：

- **Model**: 各种ROI数据结构（DefineDataType.h）
- **View**: QGView图像显示视图
- **Controller**: MainView主控制器

### 2. 核心技术实现

#### 2.1 图像显示与缩放

```cpp
// QGView.cpp - 自适应缩放算法
void QGView::GetFit() {
    qreal winWidth = this->width();
    qreal winHeight = this->height();
    qreal ScaleWidth = (image.width() + 1) / winWidth;
    qreal ScaleHeight = (image.height() + 1) / winHeight;
    
    if(ScaleWidth >= ScaleHeight) {
        ZoomValue = 1 / ScaleWidth;
    } else {
        ZoomValue = 1 / ScaleHeight;
    }
    ZoomFrame(ZoomValue);
}
```

#### 2.2 ROI基类设计

```cpp
// BaseItem.h - ROI基类定义
class BaseItem : public QObject, public QGraphicsItemGroup {
    Q_OBJECT
    Q_PROPERTY(qreal ZoomVal WRITE SetZoomVal)
public:
    enum ItemType { Circle, Rectangle, Ellipse, /* ... */ };
    virtual bool UpDate(int index) = 0;  // 纯虚函数
protected:
    QList<ControlItem*> ControlList;     // 控制点列表
    qreal scaler;                        // 缩放系数
    QColor ItemColor;                    // ROI颜色
    QPainterPath ItemPath;               // 绘制路径
};
```

#### 2.3 控制点交互系统

```cpp
// ControlItem.cpp - 控制点拖拽处理
void ControlItem::mouseMoveEvent(QGraphicsSceneMouseEvent *event) {
    if (pointType == 0) {  // 中心点
        // 移动整个ROI
        BaseItem* item = static_cast<BaseItem*>(this->parentItem());
        item->setPos(event->scenePos());
    } else {  // 控制点
        // 调整ROI形状
        SetPoint(event->scenePos());
        static_cast<BaseItem*>(parentItem())->UpDate(index);
    }
}
```

#### 2.4 旋转矩形算法

```cpp
// BaseItem.cpp - 旋转变换算法
void AfterRotate(double dAngle, QPolygonF& polygon) {
    QPointF ptCenter = (polygon[0] + polygon[2]) / 2;
    for (int i = 0; i < polygon.size(); i++) {
        double sita = atan2(polygon[i].y() - ptCenter.y(), 
                           polygon[i].x() - ptCenter.x());
        sita += dAngle;
        double distance = Distance(polygon[i], ptCenter);
        polygon[i].setX(distance * cos(sita) + ptCenter.x());
        polygon[i].setY(distance * sin(sita) + ptCenter.y());
    }
}
```

### 3. 关键技术特性

#### 3.1 缩放时线条粗细保持不变

通过在每个ROI中维护缩放系数，并在绘制时动态调整线条宽度：

```cpp
void BaseItem::SetZoomVal(qreal ZoomVal) {
    scaler = ZoomVal;
    // 更新所有控制点的缩放系数
    for(auto item : ControlList) {
        item->setProperty("ZoomVal", ZoomVal);
    }
}
```

#### 3.2 实时坐标和灰度显示

```cpp
// QGView.cpp - 鼠标移动事件处理
void QGView::mouseMoveEvent(QMouseEvent *event) {
    auto scenePos = this->mapToScene(event->pos());
    int X = scenePos.x();
    int Y = scenePos.y();
    
    // 显示坐标和灰度值
    if (X >= 0 && Y >= 0 && X < ImageCatch.width() && Y < ImageCatch.height()) {
        QRgb pixel = ImageCatch.pixel(X, Y);
        int grayValue = qGray(pixel);
        GrayValue->setText(QString("X:%1 Y:%2\nGray:%3")
                          .arg(X).arg(Y).arg(grayValue));
    }
}
```

### 4. 扩展性设计

项目具有良好的扩展性，添加新的ROI类型只需：

1. 在`DefineDataType.h`中定义数据结构
2. 继承`BaseItem`类实现具体ROI
3. 重写`UpDate()`方法处理控制点变化
4. 在`MainView`中添加对应按钮和创建逻辑

## 更新日志

- **最新版本**: 增加了灰度值和坐标值的实时显示功能
- **性能优化**: 底层逻辑调整，修复缩放相关BUG
- **稳定性提升**: 优化内存管理和事件处理机制

## 参与贡献

欢迎提交Issue和Pull Request来改进项目！

详细开发文档：https://blog.csdn.net/qq_34139994/article/details/105878101

## 许可证

本项目采用开源许可证，具体请查看LICENSE文件。

## 联系方式

- 项目地址：https://gitee.com/falion/qt-draw-region
- 技术交流：欢迎在Issues中讨论技术问题
