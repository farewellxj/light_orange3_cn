# DatOrange —— 轻量中文数据流处理工具

[![Version](https://img.shields.io/badge/version-1.0.0-orange)](datorange/__init__.py)
[![Python](https://img.shields.io/badge/python-3.13-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-GPL--3.0-green)](LICENSE)

基于 [Orange3](https://github.com/biolab/orange3) 裁剪的**纯数据表处理**可视化编程工具，提供中文图形界面，打包为单文件 Windows 可执行程序（＜200MB）。

> 移除所有机器学习、可视化、数据库组件，仅保留 **Data** 和 **Transform** 两个分类共 **21 个数据处理 widget**，通过可视化连线构建数据处理工作流。

## 截图概览

```
┌─────────────────────────────────────────────────────┐
│  文件(F)  编辑(E)  视图(V)  选项(O)  组件(W)  帮助(H)   │
├──────────┬──────────────────────────────────────────┤
│ 🔍 搜索   │                                          │
│          │     ┌──────────┐    ┌──────────────┐      │
│ 📁 数据   │     │   文件    │    │   选择列      │      │
│  ├ 文件   │     │  Data →  │───→│ ← Data       │      │
│  ├ CSV导入│     └──────────┘    │   Data →     │      │
│  ├ 数据集 │                      └──────────────┘      │
│  ├ 数据表 │                                          │
│  ├ 保存数据│                                          │
│  └ 数据信息│                                          │
│          │                                          │
│ 🔄 变换   │                                          │
│  ├ 选择列 │                                          │
│  ├ 选择行 │                                          │
│  ├ 转置   │                                          │
│  ├ 拆分   │                                          │
│  ├ 合并数据│                                          │
│  ├ ...    │                                          │
├──────────┴──────────────────────────────────────────┤
│  就绪                                                │
└─────────────────────────────────────────────────────┘
```

## 功能特性

### 21 个数据处理 Widget

| 分类 | Widget | 功能说明 |
|------|--------|----------|
| 📁 **数据** | 文件 | 从本地文件/URL 读取数据（CSV/TSV/Excel/Tab/...） |
| | CSV 导入 | 交互式 CSV 配置导入（编码、分隔符、类型推断） |
| | 数据集 | 从内置示例数据集加载（iris、titanic、housing 等） |
| | 数据表 | 以表格形式浏览和选择数据行 |
| | 保存数据 | 将数据表保存为文件（CSV/Excel/Tab/Pickle 等格式） |
| | 数据信息 | 展示数据集的列统计信息（类型、缺失值、分布） |
| 🔄 **变换** | 选择列 | 按名称/类型/角色筛选列，传递特性子集 |
| | 选择行 | 按条件表达式筛选数据行 |
| | 转置 | 将数据表行列转置 |
| | 拆分 | 按分类变量将数据拆分为多个子集 |
| | 合并数据 | 按键列横向合并两个数据集 |
| | 连接 | 纵向拼接多个数据集 |
| | 聚合列 | 对选定列执行聚合运算（求和/均值/最大/最小/...） |
| | 分组 | 按离散变量分组执行聚合统计 |
| | 透视表 | 创建数据透视表（类似 Excel） |
| | 公式 | 通过公式表达式创建新列或修改已有列 |
| | Python 脚本 | 使用 Python 脚本自定义数据处理逻辑 |
| | 编辑域 | 重命名/重排序/编辑变量属性 |
| | 数据采样 | 随机采样/分层采样/重复采样 |
| | 去重 | 按指定列或组合去重 |
| | 熔解 | 将宽表转换为长表（类似 pandas.melt） |

### 全中文界面

- 菜单栏、对话框、工具栏完整中文翻译
- Widget 名称和分类使用中文
- 信号（输入/输出）描述中文化
- 设置界面中文化

### 轻量化

| 维度 | 原始 Orange3 | DatOrange |
|------|-------------|-----------|
| Widget 数量 | ~105 | **21** |
| 分类 | 6 | **2** |
| 安装体积 | ~500MB+ | **~121MB (.exe)** |
| 依赖项 | sklearn, matplotlib, pyqtgraph, sqlalchemy... | **仅 pandas/numpy/scipy/openpyxl** |
| 启动速度 | 较慢 | **快速** |

## 快速开始

### 下载预编译版本

从 [Releases](../../releases) 页面下载 `DatOrange.exe`（约 121 MB），双击运行即可，无需安装 Python 或任何依赖。

### 从源码运行

```bash
# 环境要求
Python 3.13+
Orange3 3.40.0（安装在 site-packages 中）

# 克隆仓库
git clone https://github.com/YOUR_USERNAME/DatOrange.git
cd DatOrange

# 直接运行
python -m datorange

# 或打包为 .exe
python tools/build_exe.py
# 或
python -m PyInstaller --clean build/DatOrange.spec
```

## 项目结构

```
DatOrange/
├── datorange/                  # 核心应用包（由 Orange 重命名）
│   ├── __main__.py             # 程序入口点
│   ├── __init__.py             # 包初始化，版本号
│   ├── config.py               # 应用配置（中文默认、禁用遥测/更新）
│   ├── mainwindow.py           # 主窗口（自定义菜单）
│   ├── data/                   # 数据处理核心（Table/Domain/Variable）
│   ├── widgets/
│   │   ├── __init__.py         # 顶层 widget 发现
│   │   └── data/               # 21 个数据处理 widget
│   │       ├── __init__.py     # Widget 注册 + 信号提取
│   │       ├── owfile.py       # 文件读取
│   │       ├── owtable.py      # 数据表显示
│   │       ├── owselectcolumns.py  # 列选择
│   │       └── ...             # 其余 18 个
│   ├── preprocess/             # 数据预处理工具
│   ├── statistics/             # 统计工具
│   ├── datasets/               # 内置示例数据集
│   ├── i18n/                   # 国际化翻译文件（zh_CN.json / English.json）
│   └── icons/                  # 应用图标
├── orangecanvas/               # 画布框架（vendor 自 orange-canvas-core）
│   ├── canvas/                 # 场景/节点/连线渲染
│   ├── document/               # 交互处理（拖拽/连线/选择）
│   ├── registry/               # Widget 注册与发现
│   ├── gui/                    # GUI 组件（工具箱/工具栏/停靠窗）
│   ├── help/                   # 帮助系统
│   └── i18n/                   # 画布框架翻译
├── orangewidget/               # Widget 基类框架（vendor 自 orange-widget-base）
│   ├── widget.py               # OWWidget 基类
│   ├── gui.py                  # GUI 控件封装
│   ├── settings.py             # 设置持久化
│   └── i18n/                   # Widget 框架翻译
├── build/
│   └── DatOrange.spec          # PyInstaller 打包配置
├── tools/
│   ├── copy_sources.py         # 从 Orange3 安装复制所需源文件
│   ├── fix_imports.py          # 批量重写导入路径（Orange.* → datorange.*）
│   ├── rebuild_zh_CN.py        # 重建中文翻译文件（对齐 English.json 索引）
│   ├── build_exe.py            # PyInstaller 打包脚本
│   └── extract_translations.py # 提取翻译字符串
└── README.md
```

## 架构说明

### Widget 发现机制

Orange3 原本使用 `entry_points` 机制发现 widget，但 PyInstaller 无法检测这种动态导入。DatOrange 采用**显式静态导入 + 手动信号提取**方案：

```python
# datorange/widgets/data/__init__.py
# 1. 静态导入所有 widget 模块（PyInstaller 可检测）
import datorange.widgets.data.owfile
import datorange.widgets.data.owcsvimport
# ... 共 21 个

# 2. 注册时从 widget 类提取 Inputs/Outputs 信号
def widget_discovery(discovery):
    for mod_name, display_name, category in _WIDGETS:
        widget_cls = getattr(module, widget_cls_name)
        inputs = widget_cls.get_signals("inputs")   # ← 关键修复
        outputs = widget_cls.get_signals("outputs") # ← 关键修复
        desc = WidgetDescription(..., inputs=inputs, outputs=outputs)
        discovery.handle_widget(desc)
```

### 依赖精简策略

- **移除**：sklearn、matplotlib、pyqtgraph、sqlalchemy、PyQt5.QtWebEngine 等 ML/可视化库
- **条件导入**：对无法完全移除的模块（如 `preprocess/score.py` 中的 sklearn 引用）使用 `try/except` 包装
- **Stub 模块**：为 `classification`、`regression` 等空包提供占位模块避免导入错误

## 构建说明

### PyInstaller 打包

```bash
python -m PyInstaller --clean --noconfirm build/DatOrange.spec
```

关键配置项：
- `hiddenimports`：显式列出 PyInstaller 静态分析无法检测的模块
- `excludes`：排除 sklearn、matplotlib、pyqtgraph、sqlalchemy 等大库
- `datas`：打包中文翻译文件、Qt 翻译、图标、数据集、样式表
- `upx`：启用 UPX 压缩（排除 numpy.dll 避免加载错误）

最终输出：`dist/DatOrange.exe` ≈ 121 MB

## 技术栈

- **语言**：Python 3.13
- **GUI 框架**：PyQt5
- **数据处理**：pandas、numpy、scipy
- **序列化**：openpyxl、xlsxwriter、pickle
- **打包**：PyInstaller 6.x
- **源项目**：Orange3 3.40.0

## 许可证

本项目基于 Orange3（GPL-3.0）修改，沿用 [GPL-3.0](LICENSE) 许可证。

## 致谢

- [Orange3](https://github.com/biolab/orange3) —— 提供完整的可视化编程框架和数据处理实现
- [orange-canvas-core](https://github.com/biolab/orange-canvas-core) —— 画布框架
- [orange-widget-base](https://github.com/biolab/orange-widget-base) —— Widget 基类框架
