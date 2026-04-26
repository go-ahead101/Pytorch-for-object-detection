# PyTorch 与视觉检测

## 项目概述

本仓库用于 **计算机视觉** 相关教学与工程实践，覆盖 **图像分类（CNN）**、**目标检测（YOLO 系列）** 与 **检测数据标注管线**。代码按子目录分模块组织，各模块可独立复现，亦可串联为「标注 → 格式转换 → 训练/推理」的完整工作流。

## 目录结构

| 子目录 | 技术定位 |
|--------|----------|
| `aistudio-baidu代码` | 百度飞桨 **AI Studio** 云端实验 Notebook，面向缺陷检测等场景 |
| `CNN_cases` | **PyTorch** 卷积网络实验与 **Flask** 轻量级推理演示 |
| `labelImg-master` | **LabelImg** 图像标注工具（源码），支持 VOC / YOLO 标注导出 |
| `yolo-cases` | 目标检测数据资源与 **Pascal VOC → YOLO** 标签转换脚本 |

---

### `aistudio-baidu代码`

**定位**：从 AI Studio 导出的 **Jupyter Notebook**（如 `2531163.ipynb`），在云端算力下完成数据解压、环境自检及基于 **Paddle** 生态的检测实验（如 `steel_bug_detect` 等项目资源）。

**注意事项**： Notebook 中数据路径通常绑定 AI Studio 文件系统（如 `/home/aistudio/data/...`）。迁移至本地或其他平台时，需统一替换为实际数据集与配置文件路径，并核对其依赖的 **PaddlePaddle / PaddleDetection** 版本。

---

### `CNN_cases`

**定位**：以 **卷积神经网络** 为核心的 PyTorch 实验集，并附带基于 Web 的推理界面示例。

**内容概要**：

- **基准任务脚本**：CIFAR-10 + ResNet、MNIST + AlexNet、Stanford Cars 等典型分类任务；
- **可解释与可视化**：中间层特征、卷积核与特征图相关 `.py` / `.ipynb`（如 `cnn_viz`、`cnn_feature_map_demo`）；
- **`image_recognition/`**：**Flask** 服务示例，实现multipart 上传、前端图像预览与分类结果回显。部署与接口说明见该子目录内 `README.md`。

---

### `labelImg-master`

**定位**：**LabelImg** 开源仓库的本地副本，用于 **边界框式目标检测** 数据标注。

**能力**：在图像中绘制轴对齐矩形并指定类别，导出 **Pascal VOC（XML）** 或 **YOLO（每图一行归一化坐标）** 等格式。详细构建与使用说明见根目录 `README.rst`；生产环境也可选用 PyPI 发行包：`pip install labelimg`。

---

### `yolo-cases`

**定位**：**YOLO 目标检测** 相关样本数据与标注后处理。

**数据**：包含钢材场景等示例集（如 `steel_data`：图像、VOC 标注、转换后 YOLO 标签等）。

**工具脚本**：`convert_annotations.py` 将 **VOC 格式 XML** 批量转为 **YOLO 格式** 的归一化标签文件（`.txt`），与 LabelImg 或兼容 VOC 的标注工具输出对接。

---

## 推荐工作流

1. **数据标注**：使用 LabelImg 完成框标注并导出目标格式。  
2. **格式与目录**：在 `yolo-cases` 中运行转换脚本、按训练框架要求组织目录结构。  
3. **方法对照**：在 `CNN_cases` 中熟悉 CNN 与可视化；在 `aistudio-baidu代码` 中复现或对照云端检测流程（需先完成路径与依赖配置）。

## 使用说明

- 各子目录相对独立，请分别查阅其内文档与脚本头部说明。  
- 涉及大文件或数据集约路径时，建议通过 **环境变量** 或 **相对路径配置** 管理，避免硬编码与跨机迁移失败。
