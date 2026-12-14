# CalibLab · 在线标定板生成器

一个纯前端的相机标定板生成工具：打开浏览器，选择图案、填写物理尺寸，即可生成用于**电子显示屏**或**打印**的标定板。所有计算都在本地完成，不上传任何数据。

- 官方介绍主页：[index.html](index.html)
- 标定板生成工具：[tool.html](tool.html)

## 功能

- **多种图案**：圆点标定板（对称 / 非对称）、棋盘格、HalconBoard、ChArUcoBoard、Kalibr/AprilGrid、V-STARS、Schneider 编码块、圆形标记点。
- **编码字典**：ArUco（DICT_4x4 ~ DICT_7x7）、AprilTag（16h5 / 25h9 / 36h10 / 36h11）、Schneider（4 / 8 / 10 / 12 / 15 / 18 / 20 位）、V-STARS 内置编码表。
- **电子标定板**：全屏显示，配合 DPI 校准使用；悬浮操作组支持锁定、重置、全屏/退出，鼠标静止 3 秒自动淡出并隐藏指针。
- **物理尺寸打印**：打印时按真实毫米输出并动态设置纸张尺寸，不受屏幕 DPI 影响。
- **导入导出**：JSON 格式保存/恢复标定板参数；Halcon 板可导入 `.descr` / `.cpd` 文件。
- **定位点**：圆点与棋盘格可自由添加定位点（行、列、半径）。

## 目录结构

```
online-calib-tool/
├── index.html        # 官方介绍主页
├── tool.html         # 标定板生成工具
├── vendor/           # 本地依赖，全部离线可用
│   ├── vue.min.js
│   ├── element-ui.js
│   ├── element-ui.css
│   ├── fonts/        # Element UI 图标字体
│   └── fontawesome/  # Font Awesome 6 图标（CSS + webfonts），两页所有图标统一用它
└── README.md
```

## 本地运行

直接双击 `tool.html` 即可在浏览器打开，无需构建、无需后端、无需联网。

若要通过本地服务器访问（推荐，行为更接近线上）：

```bash
# Python 3
python -m http.server 8000
# 浏览器打开 http://localhost:8000/index.html
```

Vue 2 与 Element UI 已作为离线副本放在 `vendor/`，页面优先从本地加载；若本地文件缺失，会自动回退到 jsDelivr CDN。图标统一使用 Font Awesome 6 Free（CSS 与字体均在 `vendor/fontawesome/`，完全离线），两页不再依赖 Element UI 的图标字体。

工具页右上角的「使用说明」按钮会以弹窗形式打开使用说明与标定注意事项（点遮罩、右上角 × 或 Esc 关闭）。

## 使用要点

1. **校准 DPI**：每台显示器像素密度不同，先拖动工具底部的标尺，使其与真实长度一致，电子标定板的物理尺寸才准确。
2. **打印 PDF**：打印对话框保持 **100% 缩放**、关闭“适应页面”；黑色背景需开启“背景图形”。
3. **OpenCV 参数**：棋盘格在内角点标定时，行列数需比工具设置减 1；圆点标定板保持一致。
4. **Halcon**：圆点模式需先在 Halcon 中生成 descr 文件，再导入显示。

## 实现说明

`tool.html` 是单文件实现，便于分发与离线使用：

- ArUco / AprilTag 字典以内嵌字面量形式放在脚本中，按需解析；
- Schneider / V-STARS 编码采用按需生成 + 模块级缓存（`DICT_CACHE`），避免启动时一次性生成全部字典造成卡顿；
- 拖拽平移只改外层 SVG 的 CSS `transform`，并用 `requestAnimationFrame` 合并高频事件，不重建 SVG；
- 打印通过 `viewBox` + 毫米单位的宽高与动态 `@page` 保证物理尺寸准确。

## 参考资料

- calib.io 标定板生成器：<https://calib.io/pages/camera-calibration-pattern-generator>
- ArUco 字典：<https://aruco.picturess.top>
- V-STARS 编码块：<https://www.cnblogs.com/gshang/p/18767901/detect_coded_target>
- Schneider 编码块：<https://blog.csdn.net/iamqianrenzhan/article/details/81220562>
- 标定案例：<https://www.cnblogs.com/gshang/p/19507773/halcon_sincalib>

## 许可

MIT
